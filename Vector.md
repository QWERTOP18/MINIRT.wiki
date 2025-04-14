# 図形のベクトル方程式

## Ray（半直線）

**ベクトル方程式:**

$$
\vec{r} = \vec{ray.pos} + t \vec{ray.dir}, \quad t \geq 0
$$

- $\vec{ray.pos}$: 始点 pos_vec
- $\vec{ray.dir}$: 方向ベクトル unit_vec
- $t$: パラメータ double

---

## Sphere（球）

**ベクトル方程式:**

$$
\|\vec{p} - \vec{sq.center}\|^2 = r^2
$$

- $\vec{p}$: 任意の点 pos_vec
- $\vec{sq.center}$: 球の中心 pos_vec
- $r$: 半径 double

---

## Cone（無限円錐）

**ベクトル方程式:**

$$
\left( \vec{cone.norm} \cdot (\vec{p} - \vec{cone.vertex}) \right)^2 = \| \vec{p} - \vec{cone.vertex} \|^2 \cos^2\theta
$$

- $\vec{p}$: 任意の点 pos_vec
- $\vec{cone.vertex}$: 錐の頂点（Vertex）pos_vec
- $\vec{cone.norm}$: 軸方向ベクトル unit_vec
- $\theta$: 半頂角 double

---

## Plane（平面）

**ベクトル方程式:**

$$
(\vec{p} - \vec{pl.pos}) \cdot \vec{pl.norm} = 0
$$

- $\vec{p}$: 任意の点 pos_vec
- $\vec{pl.pos}$: 平面上の1点 pos_vec
- $\vec{pl.norm}$: normal: unit_vec

---

## Cylinder（無限円柱）

**ベクトル方程式:**

$$
\left\| (\vec{p} - \vec{cy.center}) - \left[ (\vec{p} - \vec{cy.center}) \cdot \vec{cy.normal} \right] \vec{cy.normal} \right\|^2 = r^2
$$

- $\vec{p}$: 任意の点 pos_vec
- $\vec{cy.center}$: 軸上の点（中心線上の1点）pos_vec
- $\vec{cy.normal}$: 軸方向のベクトル unit_vec
- $r$: 半径
