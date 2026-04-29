# 超表面雷达散射截面仿真与计算软件

> **司黎明教授课题组**
>
> 联系邮箱: lms@bit.edu.cn
> 课题组主页: [https://ice.bit.edu.cn/szdw/jsfc/05afa698bf7342298c646d9d4fcdb04b.htm](https://ice.bit.edu.cn/szdw/jsfc/05afa698bf7342298c646d9d4fcdb04b.htm)

## 项目简介

本项目是一款基于 **Python + Streamlit** 开发的超表面（Metasurface）雷达散射截面（RCS）仿真与计算软件。软件集成了 **CST Studio Suite** 电磁仿真引擎，支持多种超表面拓扑结构的参数化建模、电磁仿真、性能数据管理与可视化分析，并提供阵列 RCS 减缩（RCSR）计算功能。

电磁超表面是脱胎于电磁超材料的一种二维周期性平面人工电磁结构，具有灵活调控电磁波传播和电磁场分布的独特电磁特性，以及低剖面、易加工和易集成的结构特性，为天线和波束调控等创新研究带来了巨大的机遇。

雷达散射截面（Radar Cross Section, RCS）是衡量目标对雷达波反射能力的物理量，通常用 σ 表示，单位为平方米（m²），反映了目标在雷达接收方向上的反射强度。

## 技术栈

- **前端框架**: [Streamlit](https://streamlit.io/) —— Python 原生 Web 应用框架
- **科学计算**: NumPy, Pandas, Matplotlib
- **电磁仿真**: CST Studio Suite (via Python API)
- **图像处理**: PIL (Pillow)
- **开发语言**: Python 3.10+

## 项目结构

```
app_RCS/
├── app.py                          # 主应用入口，Streamlit 页面路由与 UI 逻辑
├── meta_select.py                  # 超表面类型选择页面
├── file_structure.txt              # 文件结构说明
│
├── logo.png / logo2.png            # 登录页 Logo
├── logo_siderbar_1.png             # 侧边栏 Logo
├── image1.png / image2.png         # 登录页展示图
│
├── meta_images/                    # 超表面结构示意图
│   ├── 2_para_meta.png             # 2参数超表面（正方形）
│   ├── 3_para_meta_1.png           # 3参数超表面（矩形）
│   ├── 3_para_meta_2.png           # 3参数超表面（方框）
│   ├── 3_para_meta_3.png           # 3参数超表面（圆环）
│   ├── 5_para_meta.png             # 5参数超表面（十字）
│   ├── 5_para_meta_2.png           # 5参数超表面（十字架）
│   ├── 6_para_meta.png             # 6参数超表面（圆环形拓扑）
│   ├── 11_para_meta.png            # 11参数超表面（多边形拓扑）
│   └── ...
│
├── RCS/                            # 11参数超表面（多边形拓扑）模块
│   ├── rcs.py                      # RCS 数据处理器：参数与曲线数据读写
│   ├── rcs_function.py             # RCS 曲线生成函数（幅度/相位计算）
│   ├── mybuildmodel.py             # CST 模型基类：材料、边界、求解器设置
│   ├── mybuildmodel_son1.py        # 11参数多边形拓扑模型构建（继承基类）
│   ├── post_result.py              # CST 仿真结果后处理与数据保存
│   ├── RCS_topology_demo_func.py   # 11参数拓扑仿真演示函数
│   ├── data/                       # 仿真数据存储（CSV格式）
│   │   ├── param_names.csv         # 参数名称定义
│   │   ├── x_coordinates.csv       # 频率坐标点
│   │   ├── result-para.csv         # 结构参数数据集
│   │   ├── result-mag11.csv        # S11 幅度数据
│   │   ├── result-phase11.csv      # S11 相位数据
│   │   ├── result-mag12.csv        # S12 幅度数据
│   │   └── result-phase12.csv      # S12 相位数据
│   └── images/
│       └── display_image.jpg       # 结构展示图
│
└── RCS_array/                      # 6参数超表面（圆环形拓扑）模块
    ├── DataManager.py              # 数据管理器：单元参数/性能/阵列状态管理
    ├── WebPlotter.py               # Web 绘图工具：静态图展示与动态曲线绘制
    ├── mybuildmodel.py             # CST 模型基类（同 RCS/ 目录）
    ├── mybuildmodel_son1.py        # 6参数圆环形拓扑模型构建
    ├── post_result.py              # CST 仿真结果后处理
    ├── RCS_Toroidal_demo_func.py   # 圆环形拓扑仿真演示函数
    ├── data/                       # 仿真数据存储（CSV格式）
    │   ├── param_names.csv
    │   ├── x_coordinates.csv
    │   ├── result-para.csv
    │   ├── result-totalmag0.csv    # 0° 幅度数据
    │   ├── result-totalmag1.csv    # 90° 幅度数据
    │   ├── result-totalphase0.csv  # 0° 相位数据
    │   ├── result-totalphase1.csv  # 90° 相位数据
    │   └── selected_unit_data.csv
    └── image/
        ├── unit0.png               # 阵列单元0图像
        ├── unit1.png               # 阵列单元1图像
        ├── para.png                # 参数示意图
        └── combined_image.png      # 组合阵列图
```

## 核心功能模块

### 1. 登录与导航系统

- 用户登录验证（默认用户名: `admin`，密码: `123`）
- 顶部固定导航栏，侧边栏页面切换
- 多模块分组导航：功能模块、6参数超表面、11参数超表面

### 2. 超表面类型选择

支持多种超表面拓扑结构浏览与选择：

| 类型 | 参数数量 | 几何拓扑 |
|:---:|:---:|:---|
| 多边形类 | 2参数 | 正方形 |
| 多边形类 | 3参数 | 矩形、方框 |
| 多边形类 | 5参数 | 十字、十字架 |
| 多边形类 | 11参数 | 多边形拓扑 |
| 圆形类 | 2参数 | 圆形 |
| 圆形类 | 3参数 | 圆环 |
| 圆形类 | **6参数** | **圆环形拓扑**（核心支持） |

### 3. 6参数圆环形超表面模块（RCS_array）

#### 3.1 性能查看
- 从预存参数集中选择单元参数
- 展示结构参数表格（前3个参数单位为 mm，后2个为 °）
- 显示反射幅度（Reflection Amplitude）与反射相位（Reflection Phase）数据
- 绘制 2×2 性能曲线图（totalmag0/totalphase0/totalmag1/totalphase1）
- 支持性能数据（CSV）、结构参数（JSON）、结构图片（PNG）导出

#### 3.2 电磁仿真
- 手动输入 5 个单元参数
- 调用仿真引擎计算性能数据（当前为随机数据占位，可接入 CST）
- 自动保存新参数集与性能数据到 CSV 文件
- 实时绘制性能曲线图

#### 3.3 阵列 RCS 减缩计算
- 选择单元参数集，展示单元性能曲线
- 通过 6×6 矩阵编辑器配置阵列编码状态（0/1 选择）
- 自动生成阵列组合可视化图像
- 计算阵列 RCSR（Radar Cross Section Reduction）性能曲线
- 支持计算结果与阵列图像导出

**RCSR 计算原理**：
基于阵列因子理论，对每个频率点计算 6×6 阵列在不同角度下的散射场，与金属参考面比较得到减缩量（dB）。

### 4. 11参数多边形超表面模块（RCS）

#### 4.1 性能查看
- 从预存数据集中选择参数集（基于前两个参数标识）
- 展示 11 维结构参数
- 显示 S11/S12 幅度与相位性能数据（0-40 GHz）
- 绘制性能曲线图（result-mag11/phase11/mag12/phase12）
- 支持数据与图片导出

#### 4.2 电磁仿真
- 输入 11 个结构参数（每行 5 列表单布局）
- 调用 `generate_rcs_output()` 生成幅度/相位曲线
- 自动追加新数据到 CSV 数据集
- 实时绘制 4 组性能曲线

### 5. CST 模型构建（mybuildmodel.py）

基类 `MyModel` 封装了 CST Studio Suite 的 Python API，提供：

- **单位初始化**: mm / GHz / ns / V / A
- **频率域求解器**: HF Frequency Domain（四面体网格）
- **Floquet 端口**: 支持圆极化模式
- **边界条件**: 单元周期边界（Unit Cell）+ 开放边界（Expanded Open）
- **材料库**: Copper, ITO, PET, PDMS, 自定义介质材料
- **建模操作**:
  - 三维结构：长方体、圆柱体、多边形棱柱
  - 二维曲线：折线、弧线、参数方程曲线
  - 布尔操作：加、减、交、插入
  - 变换操作：平移、旋转、镜像
  - 特征操作：拉伸成体、曲线覆盖成面、等宽线生成

#### 11参数多边形拓扑（MyModelSon1 - RCS）
构建多层 PDMS/PET/ITO 结构，包含：
- 中间层 PDMS 基板
- ITO 顶层图案（旋转矩形、圆环、方框组合）
- 底层 ITO 接地层
- 频率域求解器精细参数配置

#### 6参数圆环形拓扑（MyModelSon1 - RCS_array）
构建圆环扇形超表面单元：
- 顶层 ITO 圆环（带扇形缺口）
- 中层 PET 基板
- 底层 ITO 接地层
- 顶层 PET 覆盖层

### 6. 数据管理（DataManager.py）

核心数据管理功能：

| 功能 | 说明 |
|:---|:---|
| `load_param_names()` | 从 CSV 读取参数名称 |
| `load_x_coordinates()` | 从 CSV 读取频率坐标点 |
| `load_dataframe()` | 使用 Pandas 加载性能数据 |
| `compute_unit_performance()` | 计算单元性能（占位函数，可替换为 CST 调用） |
| `compute_rcsr()` | 计算阵列 RCS 减缩量 |
| `unit_exists()` | 检查单元参数是否已存在 |
| `add_new_unit_result()` | 添加新单元参数及性能数据 |
| `array_exists()` | 检查阵列状态是否已存在 |
| `add_new_array_result()` | 添加新阵列状态及 RCSR 数据 |

### 7. 可视化（WebPlotter.py）

- `display_static_plot()`: 显示静态结构示意图
- `draw_dynamic_plot()`: 绘制动态折线图/柱状图
- `create_combined_png_with_numbers()`: 根据 6×6 编码矩阵生成阵列组合图像

## 运行方式

### 环境依赖

```bash
pip install streamlit numpy pandas matplotlib pillow
```

> **注意**: CST Studio Suite 2020 需单独安装，并配置 Python API 路径：
> ```python
> sys.path.append(r"C:\Program Files (x86)\CST Studio Suite 2020\AMD64\python_cst_libraries")
> ```

### 启动应用

```bash
streamlit run app.py
```

应用将在浏览器中打开（默认地址: http://localhost:8501）

## 使用流程

### 单单元性能仿真流程

1. **登录系统**：使用默认账户 `admin` / `123` 登录
2. **选择超表面类型**：在"超表面选择"页面浏览不同拓扑结构
3. **查看性能**：进入对应模块的"性能查看"页面，选择已有参数集查看曲线
4. **电磁仿真**：进入"电磁仿真"页面，输入结构参数，点击"保存并仿真"
5. **结果导出**：下载性能数据（CSV）、结构参数（JSON）、结构图片（PNG）

### 阵列 RCS 减缩计算流程

1. **选择单元**：在"阵列 RCS 减缩计算"页面选择单元参数集
2. **配置阵列**：在 6×6 矩阵编辑器中为每个位置选择编码状态（0 或 1）
3. **计算 RCSR**：点击"计算阵列 RCS 减缩性能"按钮
4. **查看结果**：查看 RCSR 曲线图、阵列组合图像
5. **导出数据**：下载计算结果与阵列图像

## 数据文件说明

所有数据以 **CSV 格式**存储，便于与其他工具（Excel、MATLAB、Origin）交互：

| 文件名 | 内容 | 格式 |
|:---|:---|:---|
| `param_names.csv` | 参数名称列表 | 单行逗号分隔 |
| `x_coordinates.csv` | 频率采样点（GHz） | 单行数值 |
| `result-para.csv` | 结构参数数据集 | 每行一个样本 |
| `result-mag11/12.csv` | S 参数幅度 | 每行对应一个样本 |
| `result-phase11/12.csv` | S 参数相位（°） | 每行对应一个样本 |
| `result-totalmag0/1.csv` | 反射幅度（0°/90°） | 每行对应一个样本 |
| `result-totalphase0/1.csv` | 反射相位（rad） | 每行对应一个样本 |

## 扩展开发

### 添加新的超表面拓扑

1. 在 `meta_images/` 添加结构示意图
2. 在 `app.py` 的 `meta_data_select_page()` 中添加按钮与跳转逻辑
3. 创建新的模型构建类（继承 `MyModel`），重写 `build_model()` 方法
4. 配置对应的参数名称与数据文件路径

### 接入真实 CST 仿真

当前 `compute_unit_performance()` 和 `generate_rcs_output()` 使用随机数据作为占位。要接入真实 CST 仿真：

1. 实现参数到 CST 模型参数的映射
2. 调用 `MyModelSon1.build_model()` 构建模型
3. 调用 `model.run()` 运行仿真
4. 使用 `post_result.py` 中的函数提取 S 参数
5. 将结果转换为幅度/相位数组返回

示例代码框架：

```python
def compute_unit_performance(self, unit_params):
    # 参数映射
    para_box = {'p': unit_params[0], 'a': unit_params[1], ...}
    
    # 构建并运行 CST 模型
    model = MyModelSon1("sim", "./model", [1, 20], para_box, {})
    model.init_model()
    model.build_model()
    model.run()
    
    # 提取结果
    mag0, phase0, mag1, phase1 = result_save("./model/sim.cst")
    return mag0, mag1, phase0, phase1
```

## 关键类与函数索引

| 文件 | 类/函数 | 功能 |
|:---|:---|:---|
| `app.py` | `App` | 主应用类，页面路由与 UI |
| `app.py` | `login()` | 登录页面 |
| `app.py` | `display_parameters()` | 显示结构参数 |
| `app.py` | `plot_curves()` | 绘制幅度/相位曲线 |
| `app.py` | `array_input()` | 6×6 阵列矩阵输入 |
| `RCS/rcs.py` | `RCSHandler` | RCS 数据读写处理器 |
| `RCS/rcs.py` | `add_new_params()` | 添加新参数并生成曲线 |
| `RCS_array/DataManager.py` | `DataManager` | 数据管理与计算 |
| `RCS_array/DataManager.py` | `compute_rcsr()` | RCSR 计算 |
| `RCS_array/WebPlotter.py` | `WebPlotter` | 可视化绘图 |
| `RCS/mybuildmodel.py` | `MyModel` | CST 模型基类 |
| `RCS/mybuildmodel_son1.py` | `MyModelSon1` | 11参数模型构建 |
| `RCS_array/mybuildmodel_son1.py` | `MyModelSon1` | 6参数模型构建 |

## 注意事项

1. **CST 依赖**：软件的核心电磁仿真功能依赖 CST Studio Suite 2020，需确保正确安装并配置 Python API 路径
2. **数据一致性**：仿真数据以 CSV 格式追加存储，删除历史数据需手动编辑对应文件
3. **浏览器兼容**：推荐使用 Chrome 或 Edge 浏览器访问 Streamlit 应用
4. **内存管理**：大量仿真数据加载时可能占用较多内存，建议定期清理历史数据

## 许可与致谢

本项目由北京理工大学司黎明教授课题组开发，用于超表面电磁仿真与雷达散射截面计算研究。

---

*最后更新: 2026年4月*
