---

**HairToonMaterial** では、HairDiffuseMaterialのディフューズオプションと、ランプで制御するスペキュラオプションを使って、スタイライズされたヘアを作成できます。これにより、複雑で細かく指定したフォールオフやスペキュラ形状を作ることができます。

rdlaでランプを扱う場合、各ベクトルアトリビュート(specular_X_positions、specular_X_values、specular_X_interpolations)の要素数を同じにする必要があります。

以下の画像のいずれかを作成する例を示します。

```lua
mtl = HairToonMaterial("mtl") {
    ["specular_1_model"] = "Toon_Hair",
    ["specular_1_roughness"] = 0.25,
    ["specular_1_values"] = {0.0, 0.05, 1.0, 1.0, 1.0},
    ["specular_1_positions"] = {0.0, 0.15, 0.2, 0.5, 1.0},
    ["specular_1_interpolation"] = {1, 1, 1, 1, 1},

    ["hair_color"] = Rgb(0.351, 0.275, 0.15),
    ["bssrdf"] = 1,
    ["scattering_radius"] = 0.25,
}
```