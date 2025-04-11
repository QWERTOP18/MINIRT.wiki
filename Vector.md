
# 図形のベクトル方程式

## Ray

**ベクトル方程式:**

$$
\vec{r} = \vec{o} + t \vec{d}, \quad t \geq 0
$$

- $\vec{o}$: 始点（Origin）
- $\vec{d}$: 単位方向ベクトル（Direction）
- $t$: パラメータ

---

## Sphere

**ベクトル方程式:**

$$
\|\vec{p} - \vec{c}\|^2 = r^2
$$

- $\vec{p}$: 任意の点
- $\vec{c}$: 球の中心
- $r$: 半径

---

## Cone（円錐）

**ベクトル方程式（無限円錐）:**

$$
\left( \vec{d} \cdot (\vec{p} - \vec{v}) \right)^2 = \| \vec{p} - \vec{v} \|^2 \cos^2\theta
$$

- $\vec{p}$: 任意の点
- $\vec{v}$: 錐の頂点（Vertex）
- $\vec{d}$: 軸方向ベクトル（正規化済み）
- $\theta$: 半頂角（Angle between axis and surface）

---

## Plane（平面）

**ベクトル方程式:**

$$
(\vec{p} - \vec{p}_0) \cdot \vec{n} = 0
$$

- $\vec{p}$: 任意の点
- $\vec{p}_0$: 平面上の1点
- $\vec{n}$: 法線ベクトル（Normal vector）

---

## Cylinder（円柱）

**ベクトル方程式（無限円柱）:**

$$
\left\| (\vec{p} - \vec{c}) - \left[ (\vec{p} - \vec{c}) \cdot \vec{a} \right] \vec{a} \right\|^2 = r^2
$$

- $\vec{p}$: 任意の点
- $\vec{c}$: 円柱の軸上の点（中心線上の1点）
- $\vec{a}$: 軸方向の単位ベクトル
- $r$: 半径

---

