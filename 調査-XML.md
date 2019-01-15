`skinset`の構造を把握するときに使った方法のメモ

* `$ scripts/research.py [ToSのソース一式]`すると[こんな感じ](https://github.com/tokageel/tos-data-viewer/wiki/XML-skinset#%E3%83%87%E3%83%BC%E3%82%BF) の出力を得られる。
* `__main__`の`root_tag = 'skinset'`の行でルート要素をハードコードしているので、ここを`uiframe`とかに変更して実行すれば`uiframe`をルート要素として子要素や属性を確認できる
* 静的にどのような指定がされているかを確認できるというだけなので、実際に正しい（効果がある）記述方法であるかどうかは別問題（古い記述方法がソース上に残っていたり、IMCが正しくない記述をしているケースが散見される）
