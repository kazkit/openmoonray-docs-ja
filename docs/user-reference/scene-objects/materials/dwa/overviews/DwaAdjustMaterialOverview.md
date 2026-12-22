---
![]({{"/assets/images/user-reference/scene-objects/materials/dwa/DwaAdjustMaterial/dwa_adjust_overview.png" | absolute_url}})

**DwaAdjustMaterial** はDwaColorCorrectMaterialと同様に、既存のサーフェシンググラフに手を加えたり上書きしたりせずに、マテリアルを簡単に編集することができます。DwaColorCorrectMaterialとは異なり、複数のパラメータを変更することができ、設定済みのメッシュアトリビュートやprimvarに応じてパラメータが変更されます。ジオメトリからアトリビュートを読み取るため、マテリアル自体のパラメータはほとんどありません。 

## メッシュアトリビュートのリファレンス {#mesh-attribute-reference}
DwaAdjustMaterialには、調整に使用できるジオメトリアトリビュートの一覧があります。一覧にある名前のキーを持つアトリビュートが存在し、形式が正しければ、DwaAdjustMaterialはそのアトリビュートを読み取り、それに応じて入力に変更を適用します。

各プロパティは個別に無効にすることができます。たとえば、*adjust_roughness* のチェックを外すと粗さのアトリビュートを無視し、*adjust_color* のチェックを外すとカラーアトリビュートを無視します。

| アトリビュート | タイプ | 説明 | 注記 |
| --------- | ---- | ----------- | ----- |
| color_hue_shift	      | float | 色相を変更	| |
| color_saturation	      | float | 彩度を変更 | 相対値。1.0は変更なし |
| color_gain	          | float | カラーを乗算 | |	
| color_gain	          | カラー | カラーを乗算 | 同じ名前のfloatアトリビュートと互換性あり |
| presence_set	          | float | プレゼンスを設定 | |
| presence_set_blend	  | float | presence_setに向けて0～1でミックス | |
| presence_mult	          | float | プレゼンスを乗算 | |
| roughness_set	          | float | 粗さを設定 | |
| roughness_set_blend	  | float | roughness_setに向けて0～1でミックス | |
| roughness_mult	      | float | 粗さを乗算 | |
| roughness_remap_in_min  | float | 入力粗さの最小値	set/set_blend/multの後に適用 | |
| roughness_remap_in_max  | float | 入力粗さの最大値	機能させるには、他のすべてのroughness_remapが必要 | |
| roughness_remap_out_min | float | 出力粗さの最小値 | |
| roughness_remap_out_max | float | 出力粗さの最大値 | |
| specular_set            | float | スペキュラを設定 | |
| specular_set_blend	  | float | specular_setに向けて0～1でミックス | mix / maskingとの乗算 |
| specular_mult	          | float | スペキュラを乗算 | |	

## サンプル {#example}
DwaAdjustMaterialを使用して、シーン内の各球体のプレゼンスを調整することができます。予約済みの名前 *presence_set* でアトリビュートを作成し、それを使うようにインスタンサに指定します。次にadjust materialを作成し、ベースマテリアルにリンクします。DwaAdjustMaterialに *presence_set* を追跡するよう指示する必要がないことに注意してください。

 ```lua
sphere = SphereGeometry("/scene/geometry/sphere") {}

example_attr = UserData("example_attr) {
    ["float_key"] = "presence_set",
    ["float_values_0"] = {1.000, 0.875, 0.750,
                          0.625, 0.500, 0.375,
                          0.250, 0.125, 0.000},
}

instancer = InstanceGeometry("instancer") {
    ["references"] = {sphere},
    ["method"] = 0,
    ["positions"] = {Vec3(-3, 3, 0), Vec3( 0, 3, 0), Vec3( 3, 3, 0),
                     Vec3(-3, 0, 0), Vec3( 0, 0, 0), Vec3( 3, 0, 0),
                     Vec3(-3,-3, 0), Vec3( 0,-3, 0), Vec3( 3,-3, 0)},
    ["primitive attributes"] = {example_attr},
}

baseMtl = DwaSolidDielectricMaterial("base") {
    ["albedo"] = Rgb(0.1, 0.2, 0.7),
    ["roughness"] = 0.9,
}

adjusted = DwaAdjustMaterial("adjusted") {
    ["input_material"] = baseMtl,
}
 ```