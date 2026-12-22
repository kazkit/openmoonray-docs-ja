**VectorDisplacement** は、色が方向を示し、値の大きさがディスプレイスメントの長さを決める特殊な入力マップを使って、ジオメトリを変位させます。

ディスプレイスメントの値が大きいと、UVに大きな変形が生じることがあります。

2つのVectorDisplacementノードを組み合わせる場合は、**CombineDisplacement** を使うより、**LayerMap** または **OpMap** を使って入力データをレイヤ化するほうが効率的です。
