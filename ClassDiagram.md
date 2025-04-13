```mermaid
classDiagram

%% ====================
%% クラス定義
%% ====================

%% Object（抽象クラス）
class Object {
  +parse()
  +log()
}

%% Shape（抽象クラス）
class Shape {
  +intersect()
  +new()
  +clear()
  +t_material* material
}
Object <|-- Shape

%% 各Shapeの具象クラス
class t_sphere {
  +center: t_pos_vec
  +radius: double
}
class t_plane {
  +t_unit_vec	normal;
	+t_pos_vec	pos;
}
class t_cylinder {
  +t_pos_vec	center;
	+double		radius;
	+t_unit_vec	normal;
	+double		height;
}
class t_triangle {
  +t_pos_vec	p0;
	+t_pos_vec	p1;
	+t_pos_vec	p2;
	+t_unit_vec	normal;
}
class t_cone {
  +	t_pos_vec	vertex;
	+t_vec		normal;
	+double		angle;
	+double		height;
	+double		radius;
}
class t_ellipsoid {
  +...
}

Shape <|-- t_sphere
Shape <|-- t_plane
Shape <|-- t_cylinder
Shape <|-- t_triangle
Shape <|-- t_cone
Shape <|-- t_ellipsoid

%% Materialへの参照
t_sphere --> t_material
t_plane --> t_material
t_cylinder --> t_material
t_triangle --> t_material
t_cone --> t_material
t_ellipsoid --> t_material

%% カメラ・ライト・アンビエント
class Camera {
  +t_pos_vec pos
  +t_unit_vec dir
  +t_rect screen
  +double fov
  +t_screen* img
  +bool isupdate
  +init()
  +deinit()
}
class Light {
  +t_pos_vec pos
  +double intensity
  +t_scaled_col color
  +bool ison
  +init()
  +deinit()
}
class Ambient {
  +t_scaled_col color
}

Object <|-- Camera
Object <|-- Light
Object <|-- Ambient

Camera --> t_screen

%% Pixel & Screen
class t_pixel {
  +t_list* obj
  +t_intersect intersect
  +t_scaled_col colors[MAX_LIGHT]
}
class t_screen {
  +void* img
  +char* addr
  +int bits_per_pixel
  +int line_length
  +int endian
  +int width
  +int height
  +t_pixel** pixels
}
class t_intersect {
  +...
}
t_screen --> t_pixel : has 2D array of
t_pixel --> t_intersect

%% マテリアル
class t_material {
	+t_scaled_col	color;
	+double			gloss;
	+double			k_specular;
	+double			k_diffuse;
	+int				checker;
	+bool			mirror;
	+char			*bump;
  // file info
  +int				line;
	+char			*name;
	+char			description[256];
}


```
