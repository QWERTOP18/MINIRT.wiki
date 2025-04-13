## parse file

```mermaid
flowchart TD

    A[parse_file] -->|open file| B{fd < 0?}
    B -- Yes --> C[return NULL with error]
    B -- No --> D[get-next-line]
    D --> F[Loop]
    F -->|line is NULL| G[break]
    F -->|line is not NULL| H[res &= parse_line]
    H -- invalidな行が来ても最後までパース --> J["free(line)"]
    J --> F

    G --> K{res == false?}
    K -- Yes --> L[return NULL　描画しない]
    K -- No --> N[return objects]

```

## parse line

```mermaid
flowchart TD
Z[parse_line]
Z --> A{"empty? or commentout?"}
A -- Yes --> A1[return true]
A -- No --> L1

L1[split line by space] --> B
B{"tokens[0]"}
B -- C --> Pc[parse_camera]
B -- L --> Pl[parse_light]
B -- pl --> Ppl[parse_plane]
B -- sp --> psp[parse_sphere]
B -- cy --> pcy[parse_cylinder]
B -- cone --> Pcone[parse_cone]
B -- other --> E[Error: unknown object]
E --> F[free_tokens]
F --> G[return false]

```

## parse object

```mermaid
flowchart TD
    A[parse_sphere] --tokenの個数をcheck --> B{expect_len}
    B -->|false| C[return false]
    B -->|true| D["parse_vector(center)"]
    D --> E["parse_double(radius)"]
    E --> F["parse_color(color)"]
    F --> G{res == false?}
    G -- Yes --> I[return false]
    G -- No --> J["sphere_new"]
    J --> K[return true]
```
