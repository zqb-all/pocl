# RISC-V CI 方案分析与设计

## 当前 ARM CI 架构分析

### 1. ARM64 CI 配置 (`.github/workflows/build_arm64.yml`)

**运行环境：**
- Runner: `[self-hosted, linux, arm64]` - 使用自托管的 ARM64 机器
- LLVM 版本: 22
- 配置类型: basic

**构建特点：**
- **本地编译**: 在 ARM64 机器上直接编译和运行测试
- **CMake 配置**: 
  - 使用 ccache 加速编译
  - 编译优化: `-O2 -march=native`
  - 启用 ICD 加载器
  - LLVM 路径: `/opt/LLVM_220/bin/llvm-config`
- **测试执行**: 直接在本机运行 `run_cpu_tests`，排除 `test_shuffle_half_*` 测试
- **工作组大小**: 1024

**资源配置：**
- ccache 目录: `${{ github.workspace }}/../../../../ccache_storage`
- 最大缓存: 25GB (压缩)
- 并行度: `$(nproc)` - 使用所有可用核心

---

### 2. RISC-V CI 配置 (`.github/workflows/build_riscv64.yml`)

**运行环境：**
- Runner: `[self-hosted, linux, x64, RISCV64_CC]` - 在 x86_64 机器上交叉编译
- LLVM 版本: 22

**构建特点：**
- **交叉编译模式**: 在 x86_64 主机上交叉编译 RISC-V 二进制
- **CMake 配置**:
  - 使用工具链文件: `CMAKE_TOOLCHAIN_FILE=${TARGET_TOOLCHAIN_FILE}`
  - 目标三元组: `TARGET_TRIPLE` (如 riscv64-unknown-linux-gnu)
  - 目标 CPU: `TARGET_CPU` 
  - LLVM 目标安装: `${TARGET_ROOT}/opt/LLVM_22`
  - 禁用可加载驱动: `ENABLE_LOADABLE_DRIVERS=0`
  - CPU 变体: `KERNELLIB_HOST_CPU_VARIANTS=${TARGET_CPU}`
- **测试执行**: 
  - 使用 `run_cross_compiled_cpu_tests` 脚本
  - 通过 SSH/rsync 将编译产物同步到远程 RISC-V 硬件
  - 在真实硬件上执行测试
  - 环境变量来自 `$RISCV_CROSS_ENVIRONMENT`
- **工作组大小**: 2048
- **测试过滤**: 排除 `cpu_fail` 和 `test_large_buf`

**交叉编译测试流程：**
```bash
# 脚本: tools/scripts/run_cross_compiled_cpu_tests
1. rsync 源码目录到远程 RISC-V 机器
2. rsync 构建产物到远程机器
3. SSH 到远程机器执行 ctest
4. rsync 测试结果（日志）回本地
```

---

## ARM vs RISC-V CI 对比

| 维度 | ARM64 CI | RISC-V CI |
|------|----------|-----------|
| **编译方式** | 本地编译 | 交叉编译 |
| **Runner 架构** | ARM64 原生 | x86_64 交叉编译器 |
| **测试执行** | 本地直接运行 | 远程 SSH 执行 |
| **复杂度** | 简单 | 中等（需要远程硬件） |
| **工作组大小** | 1024 | 2048 |
| **可加载驱动** | 启用 | 禁用 |
| **环境配置** | 简单 | 需要额外的交叉编译环境文件 |

---

## RISC-V CI 方案设计

### 方案 A: RISE Project Runners (推荐用于开源项目)

#### 优势
- **零维护成本**: 完全托管的 RISC-V 硬件
- **GitHub Actions 原生集成**: 使用标准 `runs-on` 语法
- **社区支持**: 专为开源 RISC-V 项目设计
- **资源共享**: 无需购买硬件

#### 配置示例

```yaml
---
name: Linux / CPU RISC-V 64 tests (RISE Runners)

permissions:
  contents: read

on:
  push:
    branches:
      - 'main'
      - 'release*'
  workflow_dispatch:
  pull_request:
    paths-ignore:
      - 'doc/**'
      - 'CHANGES'
      - 'COPYING'
      - 'CREDITS'
      - 'LICENSE'
      - 'README.*'
      - 'tools/docker/**'

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref || github.run_id }}
  cancel-in-progress: true

env:
  POCL_MAX_WORK_GROUP_SIZE: "2048"
  CCACHE_BASEDIR: "${{ github.workspace }}"
  CCACHE_DIR: "${{ github.workspace }}/.ccache"
  BUILD_DIR: "${{ github.workspace }}/build"

jobs:
  riscv_native:
    name: LLVM ${{ matrix.llvm }} - RISC-V Native
    runs-on: riscv64  # RISE Project runner 标签
    strategy:
      fail-fast: false
      matrix:
        llvm: [19, 20, 22]  # 根据 RISE 可用版本调整
        
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Dependencies
        run: |
          # 安装必要的依赖
          sudo apt-get update
          sudo apt-get install -y \
            cmake ninja-build ccache \
            libhwloc-dev opencl-headers ocl-icd-dev ocl-icd-opencl-dev \
            clang-${{ matrix.llvm }} llvm-${{ matrix.llvm }}-dev \
            libclang-${{ matrix.llvm }}-dev libomp-${{ matrix.llvm }}-dev

      - name: Setup ccache
        uses: actions/cache@v4
        with:
          path: ${{ env.CCACHE_DIR }}
          key: ccache-riscv-llvm${{ matrix.llvm }}-${{ github.sha }}
          restore-keys: |
            ccache-riscv-llvm${{ matrix.llvm }}-

      - name: Load Env vars
        run: |
          cat ${{ github.workspace }}/.github/variables.txt >> $GITHUB_ENV

      - name: Run CMake
        run: |
          mkdir -p $BUILD_DIR
          cmake -G Ninja \
            -DCMAKE_C_COMPILER=clang-${{ matrix.llvm }} \
            -DCMAKE_CXX_COMPILER=clang++-${{ matrix.llvm }} \
            -DCMAKE_C_COMPILER_LAUNCHER=ccache \
            -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
            -DCMAKE_BUILD_TYPE=Release \
            -DCMAKE_INSTALL_PREFIX=/usr \
            -DWITH_LLVM_CONFIG=/usr/bin/llvm-config-${{ matrix.llvm }} \
            -DENABLE_ICD=ON \
            -DENABLE_SPIRV=ON \
            -DKERNELLIB_HOST_CPU_VARIANTS=generic-rv64 \
            -B $BUILD_DIR \
            ${{ github.workspace }}

      - name: Build
        run: |
          cmake --build $BUILD_DIR -j$(nproc)

      - name: Run Tests
        env:
          POCL_CACHE_DIR: "${{ runner.temp }}/GH_POCL_CACHE"
        timeout-minutes: 120
        run: |
          cd $BUILD_DIR
          ${{ github.workspace }}/tools/scripts/run_cpu_tests \
            -j$(nproc) $CTEST_FLAGS \
            -LE cpu_fail \
            -E "test_large_buf|test_shuffle_half_"

      - name: Archive Artifacts
        run: |
          cd $BUILD_DIR
          make install DESTDIR=/tmp/pocl_riscv_llvm_${{ matrix.llvm }}_${{ github.sha }}
          tar -C /tmp -caf /tmp/pocl_riscv_llvm_${{ matrix.llvm }}_${{ github.sha }}.tar.zst \
            pocl_riscv_llvm_${{ matrix.llvm }}_${{ github.sha }}

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: "PoCL-RISCV-LLVM_${{ matrix.llvm }}-${{ github.sha }}"
          path: "/tmp/pocl_riscv_llvm_${{ matrix.llvm }}_${{ github.sha }}.tar.zst"
          if-no-files-found: error
```

#### RISE Runners 注意事项

1. **Runner 标签查询**: 访问 https://riscv-runners.riseproject.dev/ 确认可用的标签
   - 可能的标签: `riscv64`, `linux-riscv64`, `ubuntu-riscv64`
   
2. **硬件规格**: 需要了解
   - CPU 核心数
   - 内存大小
   - RISC-V 扩展支持 (RVV, Zba, Zbb, etc.)
   
3. **预装软件**: 检查是否需要自行安装
   - LLVM/Clang 版本
   - CMake, Ninja
   - OpenCL 依赖

4. **限制**:
   - 可能有并发作业限制
   - 运行时长限制
   - 可能不支持所有 GitHub Actions 功能

---

### 方案 B: 自托管 RISC-V Runner (完全控制)

#### 优势
- **完全控制**: 硬件、软件、配置完全自主
- **性能优化**: 可针对特定 RISC-V 扩展优化
- **无队列等待**: 专用资源
- **持久化缓存**: ccache、依赖等可长期保存

#### 硬件选择

**选项 1: RISC-V 开发板**
- SiFive HiFive Unmatched (U740)
- StarFive VisionFive 2 (JH7110)
- Milk-V Pioneer (SG2042, 64核服务器级)
- Banana Pi BPI-F3 (SpacemiT K1)

**选项 2: QEMU 用户态模拟** (用于轻量级测试)
```bash
# 在 x86_64 上运行 RISC-V 二进制
sudo apt-get install qemu-user-static binfmt-support
# 自动透明执行 RISC-V 程序
```

**推荐配置 (生产级)**:
- Milk-V Pioneer (64核 RISC-V, 128GB RAM)
- 或者多台 VisionFive 2 组成 runner 池

#### 自托管 Runner 配置步骤

**1. 安装 GitHub Actions Runner**

```bash
# 在 RISC-V 机器上
mkdir actions-runner && cd actions-runner

# 下载 RISC-V 版本 runner (需要检查官方是否支持，可能需要从源码编译)
# 如果没有官方 riscv64 版本，使用 Docker 或自行编译

# 配置 runner
./config.sh --url https://github.com/YOUR_ORG/pocl \
  --token YOUR_TOKEN \
  --labels self-hosted,linux,riscv64,native

# 安装为服务
sudo ./svc.sh install
sudo ./svc.sh start
```

**2. 环境准备脚本**

```bash
#!/bin/bash
# setup_riscv_runner.sh

set -euxo pipefail

# 更新系统
sudo apt-get update
sudo apt-get upgrade -y

# 安装编译工具链
sudo apt-get install -y \
  build-essential cmake ninja-build ccache \
  git curl wget

# 安装多个 LLVM 版本
for LLVM_VER in 19 20 22; do
  sudo apt-get install -y \
    clang-${LLVM_VER} \
    llvm-${LLVM_VER}-dev \
    libclang-${LLVM_VER}-dev \
    libomp-${LLVM_VER}-dev \
    lld-${LLVM_VER}
done

# OpenCL 依赖
sudo apt-get install -y \
  opencl-headers \
  ocl-icd-dev \
  ocl-icd-opencl-dev \
  libhwloc-dev

# 配置 ccache
sudo mkdir -p /var/cache/ccache
sudo chmod 777 /var/cache/ccache
ccache --max-size=50G
ccache --set-config=compression=true
ccache --set-config=compression_level=1

# 创建工作目录
sudo mkdir -p /runner-workspace
sudo chmod 777 /runner-workspace
```

**3. 工作流配置 (自托管原生 RISC-V)**

```yaml
---
name: Linux / CPU RISC-V 64 tests (Self-hosted Native)

permissions:
  contents: read

on:
  push:
    branches: ['main', 'release*']
  workflow_dispatch:
  pull_request:
    paths-ignore:
      - 'doc/**'
      - 'README.*'

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref || github.run_id }}
  cancel-in-progress: true

env:
  POCL_MAX_WORK_GROUP_SIZE: "2048"
  CCACHE_DIR: "/var/cache/ccache"
  BUILD_DIR: "${{ github.workspace }}/build"

jobs:
  riscv_native:
    name: LLVM ${{ matrix.llvm }} - RISC-V ${{ matrix.variant }}
    runs-on: [self-hosted, linux, riscv64, native]
    strategy:
      fail-fast: false
      matrix:
        llvm: [22]
        variant: [generic, rvv]  # 测试不同的 SIMD 变体
        
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Load Env vars
        run: |
          cat ${{ github.workspace }}/.github/variables.txt >> $GITHUB_ENV

      - name: Detect RISC-V Extensions
        id: detect-ext
        run: |
          # 检测硬件支持的扩展
          cat /proc/cpuinfo | grep isa
          
          # 设置编译标志
          if grep -q "v" /proc/cpuinfo; then
            echo "HAS_RVV=1" >> $GITHUB_ENV
            echo "MARCH_FLAGS=-march=rv64gcv" >> $GITHUB_ENV
          else
            echo "HAS_RVV=0" >> $GITHUB_ENV
            echo "MARCH_FLAGS=-march=rv64gc" >> $GITHUB_ENV
          fi

      - name: Run CMake
        run: |
          rm -rf $BUILD_DIR
          mkdir -p $BUILD_DIR
          
          BUILD_FLAGS="-O2 ${{ env.MARCH_FLAGS }} -Wall -Wextra"
          
          cmake -G Ninja \
            -DCMAKE_C_COMPILER=clang-${{ matrix.llvm }} \
            -DCMAKE_CXX_COMPILER=clang++-${{ matrix.llvm }} \
            -DCMAKE_C_COMPILER_LAUNCHER=ccache \
            -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
            -DCMAKE_BUILD_TYPE=Release \
            -DCMAKE_C_FLAGS_RELEASE="$BUILD_FLAGS" \
            -DCMAKE_CXX_FLAGS_RELEASE="$BUILD_FLAGS" \
            -DCMAKE_INSTALL_PREFIX=/usr \
            -DWITH_LLVM_CONFIG=/usr/bin/llvm-config-${{ matrix.llvm }} \
            -DENABLE_ICD=ON \
            -DENABLE_SPIRV=ON \
            -DENABLE_LLVM_FILECHECKS=0 \
            -DKERNELLIB_HOST_CPU_VARIANTS=${{ matrix.variant == 'rvv' && 'generic-rv64,rvv-rv64' || 'generic-rv64' }} \
            -B $BUILD_DIR \
            ${{ github.workspace }}

      - name: Build
        run: |
          cd $BUILD_DIR
          ninja -j$(nproc)
          
          # 显示 ccache 统计
          ccache -s

      - name: Run Tests
        env:
          POCL_CACHE_DIR: "${{ runner.temp }}/GH_POCL_CACHE"
        timeout-minutes: 120
        run: |
          cd $BUILD_DIR
          ${{ github.workspace }}/tools/scripts/run_cpu_tests \
            -j$(nproc) $CTEST_FLAGS \
            -LE cpu_fail \
            -E "test_large_buf"

      - name: Archive Artifacts
        run: |
          cd $BUILD_DIR
          ninja install DESTDIR=/tmp/pocl_riscv_${{ matrix.variant }}_llvm_${{ matrix.llvm }}_${{ github.sha }}
          tar -C /tmp -caf /tmp/pocl_riscv_${{ matrix.variant }}_llvm_${{ matrix.llvm }}_${{ github.sha }}.tar.zst \
            pocl_riscv_${{ matrix.variant }}_llvm_${{ matrix.llvm }}_${{ github.sha }}

      - name: Upload Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: "PoCL-RISCV-${{ matrix.variant }}-LLVM_${{ matrix.llvm }}-${{ github.sha }}"
          path: "/tmp/pocl_riscv_${{ matrix.variant }}_llvm_${{ matrix.llvm }}_${{ github.sha }}.tar.zst"
          if-no-files-found: error
```

---

### 方案 C: 混合方案 (交叉编译 + 远程测试，改进现有方案)

保持现有的交叉编译模式，但改进测试流程。

#### 改进点

1. **更高效的文件同步**
```yaml
- name: Setup Remote Connection
  run: |
    # 只同步必要文件，避免重复传输
    rsync -avz --delete --exclude='.git' --exclude='build' \
      ${{ github.workspace }}/ ${REMOTE_USER}@${REMOTE_ADDRESS}:~/pocl-src/
    
    rsync -avz --delete \
      ${BUILD_DIR}/lib/ ${REMOTE_USER}@${REMOTE_ADDRESS}:~/pocl-build/lib/
```

2. **持久化远程环境**
```bash
# 在远程 RISC-V 机器上预先设置环境
# 避免每次都重新配置
```

3. **并行测试优化**
```yaml
- name: Run Tests in Parallel
  run: |
    # 将测试分片到多个 RISC-V 机器
    ssh ${REMOTE_1} "cd build && ctest -I 0,,2 -j8" &
    ssh ${REMOTE_2} "cd build && ctest -I 1,,2 -j8" &
    wait
```

---

## 推荐方案总结

### 短期 (立即可用)
**RISE Project Runners**
- 优先尝试，成本为零
- 验证 PoCL 在原生 RISC-V 上的基本功能
- 了解性能基线

### 中期 (3-6个月)
**自托管单台 RISC-V 开发板**
- StarFive VisionFive 2 或类似硬件
- 成本: ~$100-200
- 用于持续集成和日常开发

### 长期 (生产级)
**自托管 RISC-V 服务器集群**
- Milk-V Pioneer 或多台开发板组成池
- 成本: $2000-5000+
- 支持矩阵测试、性能测试、负载测试

---

## 关键技术决策

### 1. 原生编译 vs 交叉编译

| 方面 | 原生编译 (推荐) | 交叉编译 (现状) |
|------|----------------|----------------|
| **简单性** | ✅ 简单，类似 ARM CI | ❌ 复杂，需要工具链配置 |
| **调试** | ✅ 容易 | ❌ 困难 |
| **测试准确性** | ✅ 100% 真实环境 | ⚠️ 依赖远程环境 |
| **CI 速度** | ⚠️ 取决于硬件 | ✅ x86 编译快 |
| **维护成本** | ✅ 低 | ❌ 高 (两套环境) |

**建议**: 优先使用原生编译，仅在硬件资源不足时使用交叉编译。

### 2. RISC-V 扩展支持

```cmake
# 需要测试的 CPU 变体
KERNELLIB_HOST_CPU_VARIANTS:
  - generic-rv64        # 基础 RV64GC
  - rvv-rv64           # RVV 1.0 向量扩展
  - zvl128b-rv64       # 128位向量长度
  - zvl256b-rv64       # 256位向量长度
```

### 3. 测试策略

```yaml
# 测试矩阵
matrix:
  llvm: [19, 20, 22]              # LLVM 版本
  variant: [generic, rvv]         # CPU 变体
  workgroup_method: [cbs, loopvec]  # 工作组实现方式
  
# 测试过滤
exclude_tests:
  - test_large_buf          # 内存限制
  - test_shuffle_half_*     # 半精度问题
  - cpu_fail               # 已知失败
```

---

## 实施步骤

### Phase 1: 验证阶段 (1-2周)
1. ✅ 尝试 RISE Project Runners
2. ✅ 运行基础构建和测试
3. ✅ 记录性能基准
4. ✅ 识别失败的测试用例

### Phase 2: 基础设施 (2-4周)
1. 采购/配置自托管硬件
2. 安装 GitHub Actions Runner
3. 配置环境和依赖
4. 创建工作流配置文件

### Phase 3: 优化阶段 (持续)
1. 优化 ccache 配置
2. 并行化测试执行
3. 添加性能监控
4. 扩展测试覆盖率 (RVV, crypto, etc.)

---

## 成本估算

### RISE Project (免费)
- 成本: $0
- 限制: 共享资源，可能有队列

### 自托管 - 入门级
- VisionFive 2: ~$150
- 电力: ~$5/月
- 总计第一年: ~$210

### 自托管 - 生产级
- Milk-V Pioneer: ~$2000
- 或 4x VisionFive 2: ~$600
- 网络设备: ~$200
- 电力: ~$20/月
- 总计第一年: ~$2500-$3000

---

## 参考资源

- RISE Project: https://riscv-runners.riseproject.dev/
- GitHub Actions self-hosted runners: https://docs.github.com/en/actions/hosting-your-own-runners
- RISC-V 硬件: https://riscv.org/exchange/hardware/
- PoCL RISC-V 支持: 现有 `.github/workflows/build_riscv64.yml`
