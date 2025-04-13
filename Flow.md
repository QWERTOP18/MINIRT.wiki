## Abstract

```mermaid
sequenceDiagram
    participant User
    participant RTprogram
    participant minilibx

    User->>RTprogram: ./RTprogram scene.rt を実行
    RTprogram->>RTprogram: system_init(),parse_file(scene.rt)
    RTprogram->>minilibx: setup_mlx()
    RTprogram->>RTprogram: mlx_loop() 開始

    loop 毎フレーム
        RTprogram->>RTprogram: update() による描画更新
        RTprogram->>minilibx: mlx_put_image_to_window()
    end

    Note over User: User Request
    alt
        User->>RTprogram: カメラ切り替え要求
        RTprogram->>RTprogram: sys->obj->id_of_camera を変更
    end

    alt
        User->>RTprogram: ライトトグル要求
        RTprogram->>RTprogram: light->is_on をトグル
    end


    alt
        User->>RTprogram: pixelのログ要求
        RTprogram-->>User: ログ表示
    end

    alt
        User->>minilibx: ウィンドウを閉じる
        RTprogram->>RTprogram: system_exit()
        RTprogram-->>User: プログラム終了
    end

```

## Raytrace

```mermaid
flowchart TD
    A["update_pixel(ray)"] --> B["determine_target(ray, objs)"]
    B -->|No intersection| C["Return BackGround Color"]
    B -->|Intersection found| D["intersect_dispatcher(ray, obj)"]
    D --> E["Loop over lights"]
    E --> F{"is_interrupted?"}
    F -->|"Yes Skip light contribution"| E
    F -->|No| H["cal_col(ray, light, intersect)"]
    H --> H1["calculate diffuse"]
    H --> H2["calculate specular"]
    H1 --> H5["Store to pixel->colors[light]"]
    H2 --> H5

    E --> K["Sum colors over lights"]
    K --> L["Add ambient"]
    L --> N["Return final pixel color"]

    %% Style
    style H1 stroke:#00ccc8
    style H2 stroke:#00ccc8
    style L stroke:#00ccc8
    style C stroke:#4e342e
    style N stroke:#4e342e


```
