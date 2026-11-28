# 湘南国際マラソン2026 いまどこマップ（12/6当日のみ）

- 開催: 2026-12-06(日) / フル号砲 9:00 / 制限 6:30(15:30) 出典 https://www.shonan-kokusai.jp/outline/
- コース線: 公式コース図(Google My Maps)のKML → build_course.py → site/course.json（公式42.195kmに合わせて-0.2%補正、1kmごとの公式距離点と±100m内で一致）
- データ置き場: GitHub公開リポジトリ sushihayama/shonan-live-2026 （live.json / course.json / index.html）
- 表示: embed-for-blogger.html（<iframe srcdoc> 1個。Bloggerの記事HTMLに貼るだけ）。iframe内がLeaflet+OSMで live.json を90秒ごとに読む
- 公開JSONには「コース上に射影した位置」だけ。生の緯度経度は state/ (非公開) にだけ保存

## 点の追加（1件ずつ）
    cd /workspace/shonan-live
    python3 add_point.py LAT LNG ACC ISO_TIME      # 例: python3 add_point.py 35.3188 139.4040 12 2026-12-06T10:55:00+09:00
結果が `OK ...` なら site/live.json が更新済み。`REJECT: ...` なら載せない点(live.jsonは変わらないので公開不要)。
その後、公開は GitHubコネクタ(user-GitHub-xai) push_files:
    owner=sushihayama repo=shonan-live-2026 branch=main message="update"
    files=[{"path":"live.json","content":"$file:/workspace/shonan-live/site/live.json"}]
（CallDynamicToolの引数で "$file:..." が中身に置き換わる）

## その他
    python3 add_point.py --plan-start 09:12   # 5:30計画の起点＝スタートラインを越えた時刻(号砲9:00と違う場合)。再計算
    python3 add_point.py --status             # 現在のlive.jsonを表示
    python3 add_point.py --reset              # 点を全消去・設定を既定に戻す→ push_files で live.json を上書き公開
