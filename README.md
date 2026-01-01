# MSD Hepatic Vessel 数据集说明

## 数据概览

- **数据来源**: MSD Task08_HepaticVessel
- **样本数量**: 303例
- **图像格式**: NIfTI (.nii.gz)
- **图像尺寸**: 512×512×D (D因案例而异)

---

## 目录结构

```
G:\Data\reannotated\
├── imagesTr/              # CT图像
├── labelsTr0/             # MSD原版标注
├── labelsTr1/             # VSNet重标注 (原始，X轴翻转)
├── labelsTr1_flipped/     # VSNet重标注 (修正后，推荐使用)
├── check_output/          # 可视化对比图
└── README.md
```

---

## 各目录详细说明

### 1. imagesTr/
- **内容**: 原始CT图像
- **命名**: `hepaticvessel_XXX.nii.gz`
- **数量**: 303个文件

### 2. labelsTr0/ (MSD原版标注)
- **来源**: Medical Segmentation Decathlon 官方标注
- **标签语义**:
  - `0` = 背景
  - `1` = 血管 (Vessel) - 所有肝脏血管，不区分类型
  - `2` = 肿瘤 (Tumor) - 肝脏肿瘤
- **特点**: 
  - 标注较为稀疏，存在大量漏标
  - 血管占比约 0.04%-0.18%
  - 适用于血管+肿瘤的粗分割任务

### 3. labelsTr1/ (VSNet重标注 - 原始)
- **来源**: VSNet论文提供的重新标注版本
- **⚠️ 注意**: 此目录数据存在**X轴翻转问题**，与CT图像不对齐
- **不建议直接使用**

### 4. labelsTr1_flipped/ (VSNet重标注 - 修正后) ✅ 推荐
- **来源**: 对labelsTr1进行X轴翻转修正后的版本
- **标签语义**:
  - `0` = 背景
  - `1` = 肝静脉 (HV, Hepatic Vein)
  - `2` = 门静脉 (PV, Portal Vein)
- **特点**:
  - 标注精细，覆盖完整血管树
  - 血管占比约 0.3%-0.7% (是MSD的3-5倍)
  - 区分两种不同类型的血管
  - **适用于精细血管分割任务**

---

## MSD vs VSNet 标注对比

| 特性 | labelsTr0 (MSD) | labelsTr1_flipped (VSNet) |
|------|-----------------|---------------------------|
| 标注目标 | 血管+肿瘤 | 肝静脉+门静脉 |
| 标注精度 | 粗糙，漏标多 | 精细，覆盖完整 |
| 血管覆盖 | ~0.1% | ~0.5% |
| 类别数 | 3类 (背景/血管/肿瘤) | 3类 (背景/HV/PV) |
| 适用场景 | 粗分割 | 精细血管分割研究 |

---

## 使用建议

### 对于SLinkNet血管分割研究:
```
推荐使用:
- 图像: imagesTr/
- 标签: labelsTr1_flipped/
```

### 标签对应关系:
```python
# VSNet标签 (labelsTr1_flipped)
LABELS = {
    0: "Background",
    1: "HV (Hepatic Vein, 肝静脉)",
    2: "PV (Portal Vein, 门静脉)"
}
```

---

## 数据修正记录

**问题发现** (2026-01-01):
- VSNet原始标注(labelsTr1)的Affine矩阵X轴方向与CT图像相反
- 导致标注位置偏移约100-180个体素
- IoU仅0.45%

**修正方法**:
```python
# 沿X轴翻转
label_flipped = np.flip(label_data, axis=0)
# 使用CT图像的Affine矩阵
```

**修正结果**:
- 翻转后标注与CT血管位置对齐
- 可视化验证通过

---

## 参考文献

1. **MSD Dataset**: Antonelli, M., et al. "The Medical Segmentation Decathlon." Nature Communications, 2022.
2. **VSNet**: 提供重新标注的肝脏血管分割数据集

---

*文档更新: 2026-01-01*
