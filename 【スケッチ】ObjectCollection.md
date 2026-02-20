# ObjectCollection
[Autodesk公式ドキュメント - ObjectCollection](https://help.autodesk.com/view/fusion360/ENU/?guid=GUID-ded8aff3-e42d-4354-9778-aa60172f788e "ObjectCollection Object")

## スケッチオブジェクト間の交点を求める

<details>
<summary>サンプルコード</summary>

```python
from typing import List

import adsk.core
import adsk.fusion


def get_cross_point(
    sketch_obj_a: adsk.fusion.SketchCurve,
    sketch_obj_b: adsk.fusion.SketchCurve
) -> List[adsk.core.Point3D]:

    """
    スケッチオブジェクト同士の交点をList[Point3D]で返す

    :param sketch_obj_a: スケッチオブジェクト
    :type sketch_obj_a: adsk.fusion.SketchCurve
    :param sketch_obj_b: スケッチオブジェクト
    :type sketch_obj_b: adsk.fusion.SketchCurve
    :return: 交点リスト
    :rtype: List[adsk.core.Point3D]
    """

    targets = adsk.core.ObjectCollection.create()
    targets.add(sketch_obj_b)

    ok, _, points = sketch_obj_a.intersections(targets)
    if not ok or points.count == 0:
        return []
    
    result: List[adsk.core.Point3D] = list()  # 戻り値
    for i in range(points.count):
        p = points.item(i)
        p_copy = adsk.core.Point3D.create(p.x, p.y, p.z)  # オブジェクトへの直接参照を避ける
        result.append(p_copy)
    
    return result
```
</details>

<details>
<summary>サンプルコード使用例</summary>

```python
import math

import traceback
import adsk.core
import adsk.fusion


app = adsk.core.Application.get()
ui  = app.userInterface
design = adsk.fusion.Design.cast(app.activeProduct)


def run(_context: str):
    try:
        # セットアップ
        root = design.rootComponent
        sketches = root.sketches
        xz_plane = root.xZConstructionPlane
        sketch = sketches.add(xz_plane)

        # スケッチオブジェクト作成
        ## 座標セットアップ
        ### {x}, {y}, {z}, {θ}には任意の値を入れること({θ}は度数法)
        line_start = adsk.core.Point3D.create({x}, {y}, {z})  # 線分の始点
        line_end = adsk.core.Point3D.create({x}, {y}, {z})    # 線分の終点
        arc_center = adsk.core.Point3D.create({x}, {y}, {z})  # 円弧の中心点
        arc_start = adsk.core.Point3D.create({x}, {y}, {z})   # 円弧の始点
        arc_angle = math.radians({θ})                         # 円弧の角度 (math.radiansで変換せずに弧度法で直接指定してもいい)

        ## オブジェクト作成
        lines = sketch.sketchCurves.sketchLines
        line = lines.addByTwoPoints(line_start, line_end)  # SketchLineオブジェクト
        arcs = sketch.sketchCurves.sketchArcs
        arc = arcs.addByCenterStartSweep(arc_center, arc_start, arc_angle)  # SketchArcオブジェクト

        # 交点の取得
        cross_points = get_cross_point(line, arc)  # 交点リストが返る
    except:
        app.log(f'Failed:\n{traceback.format_exc()}')
```

</details>