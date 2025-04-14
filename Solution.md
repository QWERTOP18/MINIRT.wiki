# Ray × Sphere

### 条件式：

$$
\| \vec{p} - \vec{sq.center} \|^2 = r^2
$$

Rayを代入：

$$
\| \vec{ray.pos} + t\ \vec{ray.dir} - \vec{sq.center} \|^2 = r^2
$$

これは t に関する二次方程式：

$$
At^2 + Bt + C = 0
$$

- $A = \vec{ray.dir} \cdot \vec{ray.dir} = 1$
- $B = 2 (\vec{ray.dir} \cdot (\vec{ray.pos} - \vec{sq.center}))$
- $C = \| \vec{ray.pos} - \vec{sq.center} \|^2 - r^2$

<br>
<br>
<br>

| `解の個数` | `x1`, `x2` の符号       | 解釈             | `t` に使う解 | 法線 `is.normal` の向き |
| ---------- | ----------------------- | ---------------- | ------------ | ----------------------- |
| `0`        | -                       | 交点なし         | -            | -                       |
| `2`        | `x1 > 0`                | 手前で交差       | `x1`         | 外向き                  |
| `2`        | `x1 <= 0` かつ `x2 > 0` | 視点の中から交差 | `x2`         | 内向き                  |
| `2`        | `x1, x2 <= 0`           | 交点は視線の後方 | -            | -                       |
| `1`        | `x1 > 0`                | 接する           | `x1`         | 外向き                  |

---

## 交点の位置ベクトル（pos_vec）の求め方

解 \( t \) が得られたら、交点の位置ベクトルは：

$$
\vec{p} = \vec{ray.pos} + t\ \vec{ray.dir}
$$

---

## 交点での法線ベクトル（unit_vec）の求め方

交点における法線ベクトルは、中心から交点方向へのベクトルを単位化：

$$
\vec{n} = \frac{\vec{p} - \vec{sq.center}}{\|\vec{p} - \vec{sq.center}\|}
$$

---

# Ray × Plane

### 条件式：

$$
(\vec{p} - \vec{pl.pos}) \cdot \vec{pl.norm} = 0
$$

Ray代入：

$$
(\vec{ray.pos} + t\vec{ray.dir} - \vec{pl.pos}) \cdot \vec{pl.norm} = 0
$$

解くと：

$$
t = \frac{(\vec{pl.pos} - \vec{ray.pos}) \cdot \vec{pl.norm}}{\vec{ray.dir} \cdot \vec{pl.norm}}
$$

- 分母 = 0 → 平行で交点なしまたは無限個
- $t < 0$ → rayの向きと逆なので交点なし

### 交点：

$$
\vec{p} = \vec{ray.pos} + t\vec{ray.dir}
$$

### 法線ベクトル：

$$
\vec{n} = \vec{pl.norm} \quad \text{（そのまま）}
$$

---

# Ray × Cylinder（無限円柱）

### 条件式：

$$
\left\| (\vec{p} - \vec{cy.center}) - \left[ (\vec{p} - \vec{cy.center}) \cdot \vec{cy.normal} \right] \vec{cy.normal} \right\|^2 = r^2
$$

代入して：

- $\vec{o} = \vec{ray.pos}$
- $\vec{d} = \vec{ray.dir}$
- $\vec{c} = \vec{cy.center}$
- $\vec{a} = \vec{cy.normal}$
- $\vec{oc} = \vec{o} - \vec{c}$

以下を定義：

- $\vec{d}_\perp = \vec{d} - (\vec{d} \cdot \vec{a})\vec{a}$
- $\vec{oc}_\perp = \vec{oc} - (\vec{oc} \cdot \vec{a})\vec{a}$

2次方程式：

$$
\| \vec{oc}_\perp + t \vec{d}_\perp \|^2 = r^2
$$

展開すると：

$$
At^2 + Bt + C = 0
$$

- $A = \vec{d}_\perp \cdot \vec{d}_\perp$
- $B = 2(\vec{d}_\perp \cdot \vec{oc}_\perp)$
- $C = \vec{oc}_\perp \cdot \vec{oc}_\perp - r^2$

### 法線ベクトル：

$$
\vec{n} = \frac{(\vec{p} - \vec{cy.center}) - ((\vec{p} - \vec{cy.center}) \cdot \vec{cy.normal}) \vec{cy.normal}}{r}
$$

---

# Ray × Cone（無限円錐）

### 条件式：

$$
\left( \vec{cone.norm} \cdot (\vec{p} - \vec{cone.vertex}) \right)^2 = \| \vec{p} - \vec{cone.vertex} \|^2 \cos^2\theta
$$

定義：

- $\vec{o} = \vec{ray.pos}$
- $\vec{d} = \vec{ray.dir}$
- $\vec{v} = \vec{cone.vertex}$
- $\vec{a} = \vec{cone.norm}$
- $\vec{w} = \vec{o} - \vec{v}$

代入して2次方程式：

$$
At^2 + Bt + C = 0
$$

係数：

- $k = \cos\theta$
- $A = (\vec{d} \cdot \vec{a})^2 - k^2$
- $B = 2 \left[ (\vec{d} \cdot \vec{a})(\vec{w} \cdot \vec{a}) - (\vec{d} \cdot \vec{w})k^2 \right]$
- $C = (\vec{w} \cdot \vec{a})^2 - \|\vec{w}\|^2 k^2$

### 法線ベクトル：

$$
\vec{n} = (\vec{p} - \vec{v}) - (\| \vec{p} - \vec{v} \| \cos\theta) \cdot \vec{a}
$$
