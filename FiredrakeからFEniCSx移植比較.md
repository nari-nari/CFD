**You:**

firedrakeで記述したトポロジー最適化コードをfenicsxに書き換えるのは大変でしょうか？両者はバックエンドで動かしているライブラリは異なるもののフロントエンドは共通点が多いと認識しているのですが

* * *

**ChatGPT:**

結論から言うと、Firedrakeで開発したトポロジー最適化コードをFEniCSxに移植することは十分可能で、ゼロから作り直すよりは大幅に楽だと思います。 ただし、移植の難易度は、どこまでFiredrake固有の機能に依存しているかで大きく変わります。

ご認識のとおり、FiredrakeとFEniCSxはフロントエンドに多くの共通点があります。特に重要なのが、両者とも有限要素法の弱形式を記述するために UFL（Unified Form Language） を利用している点です。

ただし、次のように考えるのが適切です。

* 数式・物理モデルの移植：比較的容易
* メッシュ・境界条件・ソルバーの移植：中程度の作業
* 随伴法による設計感度計算の移植：慎重な検証が必要

さらに、2026年現在はFEniCSxにも `dolfinx-adjoint` が存在し、随伴法によるトポロジー最適化の公式な実装例も公開されています。以前と比べると、移植しやすい環境が整ってきています。

dxa

+1

## 1. FiredrakeとFEniCSxの共通部分

Firedrake

Python API

UFL

弱形式

TSFC / FInAT

PyOP2

FEniCSx

DOLFINx Python API

UFL

弱形式

FFCx / Basix

DOLFINx / C++

共通する主要な数値計算基盤

PETSc / MPI

線形・非線形方程式の求解、並列計算

ここで重要なのは、両者が単に似た文法を採用しているのではなく、弱形式を表現する言語そのものを共有していることです。

GMD

+2

例えば、拡散型の方程式について、次の弱形式はほぼそのまま利用できます。

```
F = (
    k * inner(grad(u), grad(v)) * dx
    - f * v * dx
)
```

トポロジー最適化で使用するSIMP補間、Heavisideプロジェクション、Helmholtz型フィルタ、目的関数・制約関数なども、UFLだけで表現されていれば基本的に再利用できます。

一方で、`FunctionSpace` の生成方法、`DirichletBC` の適用、`solve()` の呼び出しなどは共通APIではありません。

つまり、有限要素法の数式は維持しつつ、それを実行するプログラム部分を書き換えるのが移植作業の中心になります。

## 2. 機能別に見た移植難易度

現在開発されているような、Firedrakeを使ったトポロジー最適化プログラムを想定すると、以下のように整理できます。

|   機能   |   移植難易度   |   主な変更点   |
| --- | --- | --- |
|   UFLの弱形式   |   低   |   ほぼ流用可能   |
|   SIMP・Heaviside   |   低   |   数式を流用可能   |
|   目的関数・制約関数   |   低〜中   |   積分・評価処理の変更   |
|   フィルタ   |   中   |   Functionとソルバーの変更   |
|   メッシュ生成   |   中   |   APIの変更   |
|   境界条件   |   中   |   自由度の特定方法の変更   |
|   PETScソルバー   |   中   |   設定・呼び出し方法の変更   |
|   MMA・OCなどの最適化器   |   低〜中   |   設計変数・勾配の受け渡し   |
|   自動随伴法   |   中〜高   |   adjointライブラリの変更   |
|   周期境界条件   |   高め   |   MPCなどの追加処理   |
|   非線形連成・軸芯探索   |   高   |   解法と感度計算の再検証   |

特に、現在のトポロジー最適化プログラムが物理ソルバーと最適化器をきれいに分離できているのであれば、移植の負担はかなり小さくできます。

### コードの違いの例

例えば、Firedrakeでは次のように書きます。

```
from firedrake import *

mesh = UnitSquareMesh(40, 40)
V = FunctionSpace(mesh, "CG", 1)
u = Function(V)

bc = DirichletBC(V, 0.0, 1)
```

FEniCSxでは、同様の処理が以下のようになります。

```
from mpi4py import MPI
from dolfinx import mesh, fem

domain = mesh.create_unit_square(
    MPI.COMM_WORLD, 40, 40
)

V = fem.functionspace(domain, ("Lagrange", 1))
u = fem.Function(V)
```

境界条件はFEniCSxではさらに、`locate_dofs_topological()` などで対象自由度を特定してから `fem.dirichletbc()` を作成します。

このように、処理の概念は同じでも、実際のAPIには違いがあります。

ただし、弱形式そのものを書き換える必要はほとんどありません。

## 3. 最も重要なのは自動随伴法

ここは少し詳しく説明します。

以前のFEniCSxでは、自動随伴法を利用する環境がFiredrakeほど整備されていませんでした。

しかし2026年8月には、新しい `dolfinx-adjoint` 0.3.0 が公開されています。現在の実装ではFEniCSx 0.11以降を対象としており、次のような機能が提供されています。

* `pyadjoint` による設計感度計算
* 線形・非線形問題の随伴計算
* `ReducedFunctional` による最適化問題の表現
* HessianやTaylor testによる検証

実際に、SIMP法を用いた3次元片持ち梁のトポロジー最適化が公式デモとして公開されており、一次感度のTaylor testで約2次収束、二次感度の検証で約3次収束が報告されています。

dxa

+2

以下が参考になります。

[DOLFINx-adjoint：Topology Optimization公式デモ](https://scientificcomputing.github.io/dolfinx-adjoint/demos/topology_optimization.html?utm_source=chatgpt.com)

したがって、FEniCSxでは自動随伴法が使えない、という状況ではありません。

ただし、Firedrakeとの機能の完全な同等性が保証されているわけではなく、FEniCSx側はまだ活発に開発されている段階です。

例えば、独自にPETScの行列を操作して解く処理や、特殊な連成解法は、自動で計算履歴に記録されるとは限りません。そのような処理については、随伴演算を独自に定義する必要が生じる可能性があります。

## 4. 潤滑解析と組み合わせる場合の注意点

ここが現在の開発内容に対して最も重要だと考えています。

### Reynolds方程式・Elrod–Adams方程式

Reynolds方程式の弱形式はUFLで表現できるため、移植は比較的容易でしょう。

Elrod–Adamsモデルも、平滑化された相補性条件をUFLで記述しているなら、数式レベルの移植は容易です。

一方、次の2点は注意が必要です。

周期境界条件

ジャーナル軸受では周方向に周期境界条件が必要です。

Firedrakeには `PeriodicRectangleMesh` が用意されていますが、FEniCSxでは `dolfinx_mpc` によって周期自由度を拘束する方法が利用できます。

Firedrake 2026.10.1.dev0 documentation

+1

ただし、`dolfinx_mpc` の拘束付きソルバーと `dolfinx-adjoint` が、そのまま組み合わせて使用できるかは個別に検証する必要があります。特に設計感度の計算まで考えると、この部分は移植上のリスクになり得ます。

非線形問題と軸芯探索

軸芯位置を未知量として荷重平衡を満足させる場合、PDEと平衡方程式の連成方法が重要になります。

FiredrakeとFEniCSxのどちらであっても、反復的な軸芯探索を独立したPythonループで実装すると、随伴法がその依存関係を自動追跡できるとは限りません。

したがって、軸芯を含む連成残差を構成し、そのヤコビアンを使った陰的微分を行えるようにしておく方が、両方のライブラリに対応しやすくなります。

なお、active-set法で発生する非微分可能性の問題は、FEniCSxに移植しても解決するわけではありません。

## 5. 私ならコードをどのように構成するか

将来的に両方のライブラリを利用する可能性があるなら、次の構成を推奨します。

物理モデル・最適化問題

UFLの弱形式、目的関数、制約関数、設計変数

共通インターフェース

メッシュ、境界条件、PDE求解、感度計算

Firedrake

Backend

FEniCSx

Backend

ただし、最初から全APIを抽象化する必要はありません。

まずは弱形式、目的関数、フィルタなどの共通化しやすい部分だけを独立したモジュールにします。

そしてFEniCSxへの移植では、以下の順番で検証すると合理的です。

第1段階：解析のみを移植

固定設計変数で両者の圧力分布、負荷容量、流量などを比較する。

第2段階：設計感度の移植

FEniCSx側で随伴法を実装し、Taylor testで2次収束を確認する。

第3段階：最適化の移植

MMAやOCを接続し、最終的な設計形状、目的関数、制約条件の履歴を比較する。

## 6. 結局、移植にはどのくらいの労力が必要か

実際のコードを確認していないため正確な工数は判断できませんが、目安として次のように考えます。

|   対象   |   工数の目安   |
| --- | --- |
|   単純なPoisson方程式   |   数時間〜数日   |
|   2D線形問題の密度法最適化   |   数日〜2週間程度   |
|   随伴法を含む非線形最適化   |   数週間以上   |
|   Elrod–Adams・周期境界・軸芯探索まで含む完全移植   |   数週間〜数か月規模もあり得る   |

これらは既存コードの構造や開発環境に大きく左右される概算です。

## 私の推奨

現在の開発状況であれば、Firedrakeを主力として維持しながら、将来のFEniCSx移植を見据えて共通化を進める方針がよいと思います。

特に、現時点でFiredrakeを使った解析・最適化が機能しているなら、FEniCSxへの移植そのものを急ぐ必要はありません。

一方で、FEniCSxにも自動随伴法の環境が整ってきたことは大きな変化です。将来的な移植が現実的になっているのは間違いありません。

また、以前検討されていたFiredrakeのインストールや依存関係の問題が移植を考える理由であれば、両者の環境構築の容易さも別途比較する価値があります。

一つ確認したいのですが、今回FEniCSxへの移植を検討されている主な理由は、Firedrakeの環境構築・依存関係の問題でしょうか？ それともFEniCSxの機能や計算速度に魅力を感じているためでしょうか？

理由によっては、全面移植よりも適切な選択肢があると思います。

* * *

**You:**

Firedrakeの環境構築・依存関係の問題、FeniCSxの他のソフトウェアとの連携性・拡張性(例えばOpenFOAMなど)、Windows環境での運用などです。

* * *

**ChatGPT:**

その3つが理由であれば、FiredrakeからFEniCSxへの移行を本格的に検討する価値は十分あると思います。

特に、将来的にOpenFOAMとの連成解析や構造最適化まで発展させるのであれば、FEniCSxには明確な利点があります。

ただし、調べた結果、重要な注意点も見つかりました。

FEniCSxは導入方法の選択肢が豊富ですが、Windowsネイティブ環境での運用はまだ制約があります。 そのため、単純に「FEniCSxならWindowsで簡単に使える」というわけではありません。

## 1. 3つの観点からの比較

2026年10月時点の公式情報をもとに整理すると、次のようになります。

|   比較項目   |   Firedrake   |   FEniCSx   |
| --- | --- | --- |
|   Linuxでの環境構築   |   やや複雑   |   比較的容易   |
|   macOSでの環境構築   |   やや複雑   |   比較的容易   |
|   Windows + WSL2   |   対応   |   対応   |
|   Windowsネイティブ   |   公式の推奨経路ではない   |   実験的対応   |
|   PETScの導入   |   特定構成でのビルドが重要   |   conda等で導入可能   |
|   OpenFOAMとの連成   |   独自実装等が必要   |   公式preCICEアダプターあり   |
|   自動随伴法   |   実績豊富   |   対応あり、検証が必要   |
|   既存の最適化コード   |   そのまま利用可能   |   移植が必要   |

ここでいう「比較的容易」は、パッケージ管理を利用した標準的なインストールを想定しています。社内のOSS承認やセキュリティ審査の工数は含みません。

FEniCSx 0.11は2026年6月にリリースされ、公式にはcondaやUbuntu向けaptによる導入方法が案内されています。一方、Firedrakeの現在の公式インストール手順では、適合するPETSc環境の準備が重要な工程になっています。

FEniCS Project

+1

### Windows運用の重要な制約

FEniCSxの公式GitHubでは、Windows用condaパッケージはまだベータ段階とされています。また、Windowsネイティブ向けにはPETScとpetsc4pyが用意されておらず、JITコンパイルのためにVisual Studioも必要です。

GitHub

+1

つまり、トポロジー最適化や非線形有限要素解析にPETScを使う現在のプログラムでは、Windowsネイティブ版をそのまま採用するのは難しい状況です。

したがって、会社のWindows PCで運用する場合、FEniCSxへ移行した後も、当面はWSL2上のLinuxで動かす構成を推奨します。

これはFiredrakeにも共通する点ですが、FEniCSxならLinux側の依存関係をcondaでまとめて管理しやすくなる可能性があります。

## 2. OpenFOAMとの連成ではFEniCSxが有利

この点は、FEniCSxを選ぶ明確な理由になると思います。

現在、preCICE という連成ライブラリには、FEniCSxとOpenFOAMの両方に公式アダプターが用意されています。

OpenFOAM

流れ・対流熱伝達・流体温度

preCICE

FEniCSx

固体熱伝導・熱変形・構造解析

最適化プログラム

構造・厚さ・冷却条件などの設計変数を更新

例えば、ティルティングパッド軸受の冷却解析を考えると、次の役割分担が可能です。

* OpenFOAMでパッド周囲の冷却油の流れを解析する。
* preCICEを通じて固体表面の温度や熱流束を受け渡す。
* FEniCSxでパッド内部の温度分布と熱変形を計算する。
* 必要に応じて潤滑解析と組み合わせ、油膜厚さや負荷容量への影響を調べる。

さらに、preCICEにはOpenFOAMとFEniCSxを組み合わせた共役熱伝達（CHT）の公式チュートリアルが存在します。

![Flow over heated plate | preCICE - The Coupling Library](https://images.openai.com/static-rsc-4/0cgbu42mJdAhZUnVf26UbNz9FsWbayc-fA1TGPYwIhz0ScEXagrrIxTM-ZYkNB9tmOSvtcUjeZ78v1MujTMdj-EmhjAyWBMKyg9wE54kIdvNBni25vaCPzowPxWj6qstTUgB-6xDlClW3P5lalBYy-IJc0uhMJx-Zx976V6EaSc?purpose=inline)

[Flow over heated plate](https://precice.org/tutorials/flow-over-heated-plate/?utm_source=chatgpt.com)

OpenFOAMで流体、FEniCSxで固体を解析する組み合わせが掲載されています。連成計算の出発点として非常に参考になります。

これは単に理論上連成できるという段階ではなく、既存の実装例を参考に開発できるという点で大きな利点です。

preCICE - The Coupling Library

+2

一方、Firedrakeについては、preCICEの一般的なPython APIを介して連成を実装することは可能ですが、公式アダプター一覧にFiredrake専用のものは見当たりません。したがって、FEniCSxの方が初期開発の負担は小さくなる可能性が高いです。

preCICE - The Coupling Library

+1

### ただし、連成解析と連成最適化は別問題

ここは重要です。

preCICEで解析結果を交換できても、OpenFOAMからFEniCSxまでの設計感度が自動的に計算できるわけではありません。

例えば、冷却ノズルの位置を設計変数 $m$、パッド最高温度を目的関数 $J$ とすると、

$$\frac{dJ}{dm}$$

を計算するためには、OpenFOAM側の流動変化、伝熱係数の変化、FEniCSx側の温度変化を一貫して微分する必要があります。

FEniCSx側だけに自動随伴法を導入しても、全体の微分は完成しません。

そのため、将来の最適化を考えると次のような段階的開発が有効です。

|   段階   |   解析手法   |   設計感度   |
| --- | --- | --- |
|   ① 冷却解析   |   OpenFOAM単独   |   不要   |
|   ② 固体熱連成   |   OpenFOAM + FEniCSx   |   不要   |
|   ③ パッド構造最適化   |   CFDから得た境界条件 + FEniCSx   |   FEniCSx側で計算   |
|   ④ 完全連成最適化   |   CFD・熱・構造の双方向連成   |   全体系の随伴法などが必要   |

④まで進む場合には、OpenFOAMベースの離散随伴法フレームワークである DAFoam も候補になります。ただし、DAFoamとFEniCSxの随伴計算を統合する部分には別途開発が必要です。

GitHub

+1

## 3. 環境構築はどの程度改善するか

FEniCSxのメリットは、特に標準的なパッケージを使う場合に大きいと思います。

例えば、WSL2上にMiniforgeを導入済みであれば、FEniCSxの環境構築は次のように始められます。

Bash

```
conda create -n fenicsx-env python=3.13
conda activate fenicsx-env
conda install -c conda-forge fenics-dolfinx mpich pyvista
```

これは公式のcondaによる導入方法に沿った例です。

FEniCS Project

+1

Firedrakeの場合は、特定バージョンのPETScや周辺ライブラリを組み合わせる必要があり、環境構築時の問題が複雑になりやすい傾向があります。

一方、FEniCSxならcondaが依存関係を解決するため、利用者自身がPETScをソースからビルドする必要性を減らせます。

ただし、FEniCSxでも依存ライブラリそのものが不要になるわけではありません。さらに、会社PCではMiniforgeやconda-forgeから導入される各パッケージについて、ライセンスと脆弱性の確認が必要です。

なお、公式conda-forgeとは別に、Windowsネイティブ版PETScを含むサードパーティ製FEniCSxパッケージも公開されています。ただし、企業利用では配布元の信頼性、保守体制、依存関係を独立に評価すべきであり、現時点ではWSL2を優先します。

GitHub

## 4. 今後の開発方針としてはどうするべきか

私なら、現段階ではFiredrakeの既存資産を維持し、FEniCSxを並行評価したうえで、段階的に移行する方針にします。

|   開発対象   |   現時点の推奨   |
| --- | --- |
|   既存のジャーナル軸受・潤滑最適化   |   Firedrakeを継続   |
|   新規の固体熱伝導・熱変形解析   |   FEniCSxを有力候補に   |
|   OpenFOAMとの冷却解析連成   |   FEniCSx + preCICE   |
|   将来の完全連成最適化   |   連成感度の実現性を見て判断   |

特に既存のElrod–Adamsモデルは、周期境界条件、非線形相補性条件、軸芯探索、随伴法などが重なっているため、最初の移植対象には適していません。

最初は、シンプルな密度法トポロジー最適化問題をFEniCSxに移植するのがよいでしょう。

比較する項目は以下です。

* 環境構築と再現性
* Forward解析結果の一致
* Taylor testによる設計感度の検証
* 最適化結果の一致
* 計算時間・メモリ使用量
* ソフトウェア依存関係と社内導入の容易さ

これに加えて、FEniCSxとOpenFOAMのCHTチュートリアルを一度動かせれば、FEniCSxを採用する価値について相当明確な判断ができるはずです。

また、FEniCSxには `dolfinx-adjoint` があるため、最適化の主要機能を移植できる見込みはあります。ただし2026年8月公開の0.3.0は比較的新しい実装です。既存のFiredrake-adjointで利用している機能がすべて対応しているかは確認が必要です。

PyPI

+1

## 5. 最終的に目指す構成

長期的には以下の構成が有力だと考えます。

最適化・解析制御レイヤー

設計変数・目的関数・最適化アルゴリズム

FEniCSx

潤滑・熱・構造・設計感度

OpenFOAM / DAFoam

CFD・対流熱伝達・CFD感度

preCICEなどによる連成

温度・熱流束・変位・圧力などを交換

Windows + WSL2 / Linux

VS Codeで開発、Linuxで数値計算を実行

ここでFEniCSxとOpenFOAM/DAFoamを使用する構成は、将来の到達目標であり、完全な連成最適化がそのまま実現できることを意味するものではありません。

なお、既存のFiredrake版も比較検証用のソルバーとして残しておくと、FEniCSxの実装が正しいかを確認する際に有用です。

### 結論

今回挙げられた3つの理由のうち、私が最も重視するのは OpenFOAMなどの外部ソフトウェアとの連携性 です。

環境構築の容易さにも改善の余地がありますが、Windowsネイティブ運用については過度な期待はできません。

一方、preCICEの公式アダプターと実例が存在する点は、将来の冷却・熱・構造連成の開発にとって具体的なメリットです。

そのため、最終的にFEniCSxを主力にすることも視野に入れ、まずは小規模な最適化コードの移植とOpenFOAM連成の動作検証を進めるという方針を推奨します。これなら現在のFiredrakeでの開発成果を無駄にせず、移行の判断ができます。

* * *

**You:**

FEniCSxの一番の欠点はpyadjointとの連携がまだだった点だと思っていたのですが、そちらはもう解決されたのでしょうか？
それ以外に、例えば境界条件の対応範囲やメッシュ生成などでメリット・デメリットはある？

* * *

**ChatGPT:**

結論から言うと、FEniCSxにおけるpyadjoint非対応という最大の弱点は、2026年に大きく改善しました。ただし、Firedrakeと同等の成熟度に達したとまでは言えません。

また、境界条件やメッシュ生成についても、両者には意外に大きな違いがあります。

特に、現在開発されているジャーナル軸受の潤滑解析・トポロジー最適化を基準にすると、自動随伴法と周期境界条件が移植時の最大の確認事項になると考えます。

## 1. pyadjointとの連携は解決されたのか？

![Topology optimization implementation flow chart | Download Scientific Diagram](https://images.openai.com/static-rsc-4/Izy8AsgNwg6KZ2wRX3E5MY6BbIFinhwsHMOMzkY_A762X9tX-v_rv6ADcKUWRJW3Z0z1uj7cCKanp1OwG9mqVyTpoki_2Q-3MaB1cBGFDjkyxY8pYIVkIMD97kOzpOBcKeyRKdl-34GgeiN8UY1Gyfhs9Te-ywL0FGm024CPBwU?purpose=inline)

DOLFINx-Adjoint

最新版 0.3.0 — 2026年8月6日公開

FEniCSxの解析操作をpyadjointに記録し、勾配・Hessianなどを計算するライブラリです。

[GitHub公式リポジトリ](https://github.com/scientificcomputing/dolfinx-adjoint?utm_source=chatgpt.com)

2026年10月23日現在、`dolfinx-adjoint` 0.3.0 が公開されています。FEniCSx 0.11以降に対応し、内部で `pyadjoint` を使用します。

PyPI

+1

実装されている主な機能は次のとおりです。

* 線形・非線形PDEの自動随伴計算
* `Function` や `Constant` に対する感度計算
* `ReducedFunctional` を用いた最適化
* 勾配およびHessian・Hessian-vector積の計算
* Taylor testによる設計感度の検証
* Dirichlet境界条件自体を設計変数とする最適化

特に注目したいのは、次の公式デモが公開されていることです。

[SIMPによる3次元トポロジー最適化](https://scientificcomputing.github.io/dolfinx-adjoint/demos/topology_optimization.html?utm_source=chatgpt.com)

密度を設計変数とし、随伴法による勾配とHessian-vector積を使って最適化する例です。

[Stokes方程式の境界条件最適化](https://scientificcomputing.github.io/dolfinx-adjoint/demos/boundary_control.html?utm_source=chatgpt.com)

Dirichlet境界値を設計変数として感度を求める例です。

これは相当に大きな進歩です。少なくとも、一般的な密度法トポロジー最適化をFEniCSxで自動随伴法により実装するための基本機能は揃ったと評価できます。

dxa

+2

ただし、Firedrake-adjointは長い運用実績があり、Firedrakeの解析操作と比較的密接に統合されています。

対してDOLFINx-Adjointの開発者自身が、従来のdolfin-adjointと同等の包括的な機能を将来的に提供することを目標としている、と説明しています。つまり現時点ではまだ機能面で差があります。

GitHub

## 2. 境界条件の対応範囲を比較

境界条件に関しては、基本的な対応範囲はほぼ同じですが、周期境界条件の実装方法に大きな差があります。

|   境界条件   |   Firedrake   |   FEniCSx   |
| --- | --- | --- |
|   Dirichlet（値指定）   |   標準対応   |   標準対応   |
|   Neumann（流束指定）   |   UFLで記述   |   UFLで記述   |
|   Robin（熱伝達など）   |   UFLで記述   |   UFLで記述   |
|   Nitsche法   |   実装可能   |   実装可能   |
|   周期境界条件   |   組み込み周期メッシュ   |   主にMPCで対応   |
|   非一致メッシュ間の拘束   |   追加実装等   |   dolfinx_mpc   |
|   接触・滑り拘束   |   追加実装等   |   dolfinx_mpc等   |
|   非線形・解依存境界条件   |   UFLで記述   |   UFLで記述   |

標準的なDirichlet・Neumann・Robin条件については、FEniCSx側にも具体的なチュートリアルが用意されています。

FEniCSx tutorial

+2

### 2.1 周期境界条件はFiredrakeの方が簡単

ジャーナル軸受の解析では、周方向に

$$p(0,z)=p(2\pi,z)$$

という周期条件が必要になります。

Firedrakeでは、例えば次のように周期メッシュを作れます。

```
mesh = PeriodicRectangleMesh(
    nx, ny, 2*pi, L,
    direction="x",
    quadrilateral=True
)
```

メッシュのトポロジーそのものに周期性を持たせられるため、境界の自由度を別途拘束する必要がありません。

一方、FEniCSxでは通常、`dolfinx_mpc` を使って周期境界の自由度を関連づけます。

Firedrake

周期トポロジーを持つメッシュ

FEniCSx

境界自由度をMPCで対応付け

概念図。FEniCSxでも同じ周期解を得られますが、自由度の拘束処理が必要になります。

`dolfinx_mpc` は周期境界だけでなく、すべり条件や接触に関連する拘束も扱える柔軟な実装です。

ただし、2026年7月にはMPCをDOLFINx本体へ統合する提案が出された段階であり、少なくとも安定版0.11では別パッケージとして扱う必要があります。

GitHub

+2

そして、最も重要なのが次の点です。

`dolfinx_mpc` の周期拘束と `dolfinx-adjoint` を組み合わせた感度計算については、公式に検証された実装例を確認できませんでした。

通常の有限要素解析に問題がなくても、MPCによる自由度の縮約を随伴系へ正しく反映できるとは限りません。

ジャーナル軸受への移植では、ここを最初に検証すべきです。

### 2.2 熱解析の境界条件は両者とも十分

ティルティングパッドの冷却解析で必要となる、次のような境界条件は両方で対応できます。

$$-k\nabla T\cdot\boldsymbol n =h(T-T_{\mathrm{oil}})$$

これはRobin境界条件なので、Firedrake・FEniCSxともにUFLの境界積分として記述できます。

設計変数がパッド形状や熱伝導率分布であれば、弱形式の微分に必要な構造も基本的に共通です。

ただし、熱伝達率 $h$ をOpenFOAMから補間して取り込む場合、その補間操作を設計感度計算まで追跡できるかは別途検証が必要です。

## 3. メッシュ生成・操作のメリットとデメリット

こちらは用途によって評価が逆転します。

|   項目   |   Firedrake   |   FEniCSx   |
| --- | --- | --- |
|   矩形・直方体など   |   容易   |   容易   |
|   Gmshとの連携   |   公式例あり   |   APIが充実   |
|   複雑な3D CAD形状   |   Gmsh等で対応   |   Gmsh等で対応   |
|   周期メッシュ   |   組み込み機能が便利   |   MPC等で実現   |
|   押し出しメッシュ   |   特に強い   |   外部生成等で対応   |
|   局所メッシュ細分化   |   対応   |   対応   |
|   複数サブメッシュ   |   対応   |   API・連成例が充実   |
|   非一致メッシュ間の場の転送   |   対応方法あり   |   随伴対応デモあり   |
|   並列メッシュ分割   |   対応   |   対応   |

FEniCSx 0.11ではGmsh連携に加え、混合トポロジーメッシュの読み込みやサブメッシュ関連機能の整備も進んでいます。

DOLFINx Python 0.11.0.post0

+3

### 3.1 Gmshとの連携はFEniCSxが使いやすそう

FEniCSxには `dolfinx.io.gmsh` が用意されており、Gmshのモデルからメッシュ、セル領域タグ、境界タグなどを読み込めます。

例えば、Gmsh側でパッドの固体領域、給油・冷却領域、接触界面などを定義し、それぞれに境界条件を割り当てる設計と相性がよいです。

一方、FiredrakeもGmshと連携でき、OpenCASCADEを使用したモデル作成の公式例があります。したがって、Gmshに対応しているかどうかではなく、APIの使い勝手や周辺連成機能で比較するべきです。

DOLFINx Python 0.11.0.post0

+1

### 3.2 押し出しメッシュはFiredrakeに大きなメリット

Firedrakeには専用の `ExtrudedMesh` があります。

単に2次元メッシュを3次元化できるだけでなく、次のような機能があります。

* 一様・半径方向の押し出し
* 柱ごとに異なる層数
* 水平方向・厚さ方向で異なる有限要素空間
* 水平・鉛直界面を区別した積分

![Extruded Meshes in Firedrake — Firedrake 2025.11.0.dev0 documentation](https://images.openai.com/static-rsc-4/QyL8vBjE54qqJANh-cPPGd2mBQv6BMV1y5QzMqxy-N9aiV7-WJEYD03SRtWdwxzlsV_xq6KZg623Cf6vHDdx9xYYe1ar29iAkoJ3Sfn2RhmE5Ce5fI_73WDHcUbpyyNa7-qWoLaNDTcviiYYWGpr4ZGDk9C8Kytfy3hTASxRAjE?purpose=inline)

![Extruded Meshes in Firedrake — Firedrake 2025.11.0.dev0 documentation](https://images.openai.com/static-rsc-4/i0BxbbqO6qTAB0t_xn5rcV_AspqnynjmMt3qCMvAyIzM7sQVmmi2XCPDJqdx9ojat8b_vPz42rt57Md6efkLRyd8YS7NcB3m9SlB6oQPndS7jqd3041A8PFgOC7mM2M5QlbgzC4Hoh7rDNFYWy4eMxvYkGZB3cW2z2ASpY5WaXE?purpose=inline)

この機能は、厚さ方向の離散化を細かくする必要がある潤滑解析や熱解析で魅力的です。

Firedrake 2026.10.1.dev0 documentation

FEniCSxでもGmshなどで層状メッシュを生成して解析できますが、Firedrakeのように押し出し構造を利用する専用機能が充実しているわけではありません。

例えば、今後油膜厚さ方向まで分解した流動・温度解析をFEMで実装するのであれば、Firedrakeにも有力なメリットが残ります。

ただし、現在開発中の2次元ReynoldsモデルやElrod–Adamsモデルでは、厚さ方向を直接メッシュ分割しないので、この違いはそれほど重要ではありません。

### 3.3 複数領域の連成はFEniCSxが魅力的

FEniCSxでは、サブメッシュを抽出し、異なるメッシュ上の場を扱う機能が整備されています。

そして、DOLFINx-Adjointには非一致メッシュ間の補間を伴う最適化デモまで用意されています。

[Non-Matching Gridsの随伴最適化デモ](https://scientificcomputing.github.io/dolfinx-adjoint/demos/demo_nonmatching_grids.html?utm_source=chatgpt.com)

このデモでは、粗いメッシュ上の制御変数を細かいメッシュへ転送し、その操作も随伴法で微分しています。勾配のTaylor testで2次に近い収束も報告されています。

dxa

冷却解析で流体側と固体側のメッシュが一致しない場合や、異なる解像度の物理ソルバーを組み合わせる場合に参考になります。

ただし、OpenFOAMなどの外部ソルバーとの連成全体を自動微分できるという意味ではありません。

## 4. DOLFINx-Adjointでまだ注意したい部分

実は、最新の公式デモに興味深い注意書きがあります。

サブメッシュ・界面連成の最適化例では、特定の境界条件の記録方法によってTaylor testが失敗する問題が記述されています。また、特定の `entity_maps` を含むスカラー積分の記録にも制約が説明されています。

dxa

これは開発者が実際の感度検証を行い、未解決の問題を明示しているという意味で有益な情報ですが、同時に新しい機能を無条件で信用できないことも示しています。

現在の最適化プログラムについて、特に気になる部分を整理すると以下のとおりです。

|   機能   |   FEniCSxでの見通し   |
| --- | --- |
|   SIMP・Heaviside   |   良好   |
|   Helmholtzフィルタ   |   良好   |
|   Reynolds方程式   |   良好   |
|   平滑化Elrod–Adams   |   実装可能、感度検証が必要   |
|   DG・SUPG   |   実装可能   |
|   周期境界＋随伴法   |   優先検証項目   |
|   軸芯探索を含む全微分   |   独自の連成設計が必要   |
|   Active-set法の感度   |   両者とも注意が必要   |
|   OpenFOAM連成感度   |   別途開発が必要   |

特に軸芯探索は、どちらのライブラリでも無条件に自動微分されるとは限りません。

PDEと荷重平衡をまとめた連成方程式を作るか、軸芯探索の陰的微分を独立に実装する方針が必要です。

## 5. 総合評価

これまでの議論を踏まえると、私は以下のように評価します。

|   観点   |   相対的な評価   |
| --- | --- |
|   自動随伴法の成熟度   |   Firedrakeが有利   |
|   単純な周期解析   |   Firedrakeが有利   |
|   押し出し・層状メッシュ   |   Firedrakeが有利   |
|   一般的な境界条件   |   ほぼ同等   |
|   複雑な3D形状の扱い   |   両者とも対応   |
|   GmshのAPI連携   |   FEniCSxが便利   |
|   サブメッシュ・連成例   |   FEniCSxが魅力的   |
|   OpenFOAM連成エコシステム   |   FEniCSxが有利   |
|   パッケージ導入の選択肢   |   FEniCSxが有利   |
|   Windowsネイティブ運用   |   両者とも制約あり   |

したがって、FEniCSxが全体的にFiredrakeの上位互換というわけではありません。 むしろ、Firedrakeは独自の得意分野を持っています。

### 今の段階で移植を判断するなら

私なら、次の4つだけ先に試します。

1. FEniCSx + DOLFINx-Adjointで単純な2Dトポロジー最適化を実行する。
2. `dolfinx_mpc` を使った周期Reynolds方程式を解く。
3. その周期Reynolds方程式の設計感度についてTaylor testを行う。
4. 平滑化Elrod–Adamsモデルを移植し、非線形ソルバーと随伴感度を検証する。

特に3番が成功するかどうかが、ジャーナル軸受用のFEniCSx移植を判断する大きな分岐点になると思います。

これが成功すれば、Firedrakeを採用していた大きな理由の一つがなくなります。

逆に、周期境界条件と随伴法の相性が悪いのであれば、既存の潤滑解析はFiredrakeに残し、熱・構造・CFD連成にはFEniCSxを使う構成も十分合理的です。

現時点での私の評価は、FEniCSxは既にトポロジー最適化の実用的な候補になったものの、複雑なPDE制約付き最適化ではFiredrakeの方がまだ安心して使える部分がある、というものです。

* * *

**You:**

dolfinx_mpcは設定が難しいの？firedrakeの周期境界条件に対するデメリットがいまいち分かりません

* * *

**ChatGPT:**

結論として、`dolfinx_mpc` による周期境界条件の設定は、それほど難しくありません。 特に、ジャーナル軸受のように周方向の端同士を対応させるだけなら、比較的簡単です。

私の前の説明では、Firedrakeの周期境界条件がかなり有利であるかのように述べましたが、CG（連続Galerkin法）で通常のPDEを解くだけなら、その差は小さいと考えてよいです。

本当に重要な違いは、次の3点です。

1. Firedrakeはメッシュそのものが周期的なのに対し、FEniCSxは`dolfinx_mpc`で自由度同士を拘束する。
2. FEniCSxでは、MPCに対応した行列組み立て・ソルバーを利用する必要がある。
3. 自動随伴法やDG法と組み合わせる場合には、この違いが大きくなる可能性がある。

## 1. コードを比較すると、違いはそれほど大きくない

ジャーナル軸受を展開した長方形領域を考えます。

$$0\leq x\leq 2\pi,\qquad 0\leq z\leq L$$

周方向の周期条件は、

$$p(0,z)=p(2\pi,z)$$

です。

左右の緑色の境界で同じ圧力になるようにする。

### Firedrakeの場合

```
mesh = PeriodicRectangleMesh(
    100, 30,
    2*np.pi, L,
    direction="x",
    quadrilateral=True
)

V = FunctionSpace(mesh, "CG", 1)
```

これだけで、周方向に周期的なメッシュ・関数空間が作成されます。

GitHub

### FEniCSx + dolfinx_mpcの場合

以下は、公式の幾何学的周期拘束の例に沿ったコードです。

Python

Run

Code content unavailable

周期拘束を作成する部分は、実質10〜15行程度です。

GitHub

+1

したがって、単純な周期条件の指定だけなら、FEniCSxも十分簡単です。

ただし、FEniCSxではこれに加えて、MPC対応の`LinearProblem`または`NonlinearProblem`で方程式を解きます。

例えば線形問題なら、

```
from dolfinx_mpc import LinearProblem

problem = LinearProblem(
    a, L_form, mpc,
    bcs=[],
    petsc_options={
        "ksp_type": "preonly",
        "pc_type": "lu"
    },
    petsc_options_prefix="periodic_"
)

uh = problem.solve()
```

のようにします。

つまり、通常のDOLFINxの問題クラスをMPC対応版に変更すればよい設計になっています。

## 2. ただし、2026年9月に重要な進展がありました

今回調べていて、比較結果を大きく変える新しい情報が見つかりました。

2026年9月22日に公開された `scifem` 0.24.0から、FEniCSxでもFiredrakeのようにメッシュのトポロジーそのものを周期化できるようになっています。

これは今回の用途にとって、`dolfinx_mpc`以上に重要な選択肢かもしれません。

開発者のJørgen S. Dokken氏が、FEniCSの公式コミュニティでこの機能を発表しています。

FEniCS Project

+1

FEniCSxで利用できる2種類の周期境界

dolfinx_mpc

通常の長方形メッシュを保持し、左右端の自由度を拘束する。

拘束付き行列組み立て

scifem.periodic

左右端の頂点を同一視して、メッシュ自体を周期化する。

通常のFEM組み立て

`scifem.periodic` の公式コード例は次のとおりです。

```
from scifem.periodic import create_periodic_mesh

def indicator(x):
    return np.isclose(x[0], Lx)

def mapping(x):
    y = x.copy()
    y[0] -= Lx
    return y

periodic_mesh, _, _ = create_periodic_mesh(
    domain, indicator, mapping
)

V = fem.functionspace(
    periodic_mesh, ("Lagrange", 1)
)
```

これは基本部分を抜粋したものです。MPI並列で使用する場合は、元のメッシュを `GhostMode.shared_facet` に対応した設定で作成する必要があります。

公式ドキュメント：

[scifem：Poisson on a periodic mesh](https://scientificcomputing.github.io/scifem/examples/periodic_poisson.html?utm_source=chatgpt.com)

この方法なら、MPC対応の行列組み立ては不要です。

さらに、周期境界が内部ファセットとして扱われるため、`dS` を使ったDG法の数値流束にも対応できます。

つまり、Firedrakeが持っていた周期メッシュの大きなメリットが、FEniCSxでも利用可能になったことになります。

もっとも、新しい外部ライブラリなので、長期間の運用実績という点ではまだFiredrakeに分があります。

## 3. 本当のデメリットはどこにあるのか？

整理すると、次の比較になります。

|   比較項目   |   Firedrakeの周期メッシュ   |   FEniCSx + MPC   |   FEniCSx + scifem   |
| --- | --- | --- | --- |
|   周期条件の設定   |   非常に簡単   |   簡単   |   簡単   |
|   CG法   |   対応   |   対応   |   対応   |
|   DG法の周期数値流束   |   対応   |   制約あり   |   対応   |
|   標準ソルバーの利用   |   可能   |   MPC対応版が必要   |   可能   |
|   pyadjointとの統合   |   実績あり   |   未確認   |   検証が必要   |
|   メッシュの可視化   |   周期メッシュへの配慮が必要   |   通常メッシュを利用   |   元メッシュへの転送が必要   |
|   実装の成熟度   |   高い   |   比較的高い   |   新しい   |

### MPCが随伴法で問題になる理由

MPCでは、通常の自由度 $\boldsymbol u$ を、独立した自由度 $\hat{\boldsymbol u}$ と拘束行列 $K$ を使って、

$$\boldsymbol u=K\hat{\boldsymbol u}$$

と表します。

通常の有限要素方程式が

$$A\boldsymbol u=\boldsymbol b$$

であれば、MPCによって

$$K^\mathsf{T}AK\hat{\boldsymbol u} =K^\mathsf{T}\boldsymbol b$$

という縮約された方程式に変換されます。

ここで重要なのは、この縮約自体は随伴法と矛盾しないことです。

周期拘束が設計変数に依存しないなら、縮約された方程式に対して随伴法を適用すればよいだけです。

問題は実装面にあります。`dolfinx_mpc` の専用ソルバーによる操作が `dolfinx-adjoint` の計算履歴に記録されるとは限りません。

実際、DOLFINx-Adjointの公式APIは標準DOLFINxの `LinearProblem` や `NonlinearProblem` を拡張する設計です。MPC対応ソルバーとの統合は別途確認が必要です。

dxa

その点、`scifem.periodic` で作成した周期メッシュなら、通常のDOLFINxソルバーを使えるため、随伴法との統合も構造的には単純になります。

ただし、scifemの周期メッシュとDOLFINx-Adjointを組み合わせたTaylor testの成功例までは確認できていません。

### DG法では違いがさらに大きい

MPCは基本的に自由度間の拘束を追加する仕組みです。

しかし、DG法では周期境界の左右で数値流束を交換する必要があります。

例えば、周方向に輸送される変数 $\theta$ について、

$$\widehat{F}_{x=0} = \widehat{F}_{x=2\pi}$$

を適切な向きで成立させる必要があります。

単に両端の自由度を一致させても、内部ファセット積分によるDGの数値流束が自動的に構成されるわけではありません。

この点についても、scifem開発者は、MPC方式が連続Lagrange要素に限定されてきたことと、周期トポロジーメッシュではDGの `dS` 積分が可能になることを明示しています。

FEniCS Project

これは、将来的にDG+upwind法や有限体積法に近い数値流束処理を検討する場合には重要な差です。

## 4. 現在の潤滑最適化プログラムに対する推奨

これまでのCG+SUPGによるElrod–Adamsモデルを想定すると、私は次のように考えます。

周期境界条件が理由でFEniCSxへの移植を避ける必要は、ほとんどなくなったと思います。

特に、次の方針が有力です。

* まず `scifem.periodic` による周期メッシュを使用する。
* 通常のDOLFINxソルバーでReynolds方程式を解く。
* DOLFINx-Adjointを接続してTaylor testを行う。
* その後、CG+SUPGによるElrod–Adamsモデルに拡張する。

なお、scifemの周期メッシュ方式では、公式ドキュメントにあるように、MPI用の `shared_facet` 設定と、可視化のための元メッシュへの転送処理が必要です。

scifem

+1

今後の開発方針に関しては、今回見つかったscifemの新機能で、私のFEniCSxに対する評価はかなり上がりました。

以前は「Firedrakeの周期メッシュ機能がFEniCSxにはない」という明確な差がありましたが、2026年9月以降はその差がかなり縮まっています。

残る最大の確認事項は、周期境界条件そのものではなく、DOLFINx-Adjointが非線形Elrod–Adamsモデルの設計感度を正しく計算できるかだと思います。

* * *

**You:**

fireshapeのような形状最適化への対応は、fenicsxは不足しているでしょうか？

* * *

**ChatGPT:**

はい。Fireshapeのような「メッシュ変形型の形状最適化」に関しては、2026年10月現在でもFiredrakeの方が優れている部分があると思います。

ただし、FEniCSx側も進歩しています。特に2026年には、FEniCSxベースの形状最適化ツール「FormOpt」の論文が発表されました。

重要なのは、FireshapeとFormOptでは形状を最適化する仕組みそのものが異なるという点です。

## 1. FireshapeとFEniCSx側の選択肢

|   機能   |   Fireshape（Firedrake）   |   FEniCSx   |
| --- | --- | --- |
|   密度法トポロジー最適化   |   別途実装   |   dolfinx-adjointで可能   |
|   メッシュ変形型形状最適化   |   専用フレームワークあり   |   独自実装が中心   |
|   レベルセット型形状最適化   |   別途実装   |   FormOptが存在   |
|   形状感度の自動計算   |   pyadjointと統合   |   UFLで可能、随伴統合は要検証   |
|   メッシュ変形の正則化   |   Fireshapeに組み込み   |   独自実装が中心   |
|   B-splineによる形状制御   |   Fireshapeに組み込み   |   独自実装が必要   |
|   メッシュ品質を考慮した最適化   |   Fireshapeに機能あり   |   手法に応じて実装   |
|   位相変化（穴の生成・消滅）   |   基本的に対象外   |   FormOptのレベルセット法で対応可能   |

Fireshapeは形状感度だけでなく、設計変数の表現、メッシュ変形、正則化、制約付き最適化までを統合しています。

Fireshape 0.0.1 documentation

+1

一方、FEniCSxのFormOptは、2026年9月に掲載された論文で紹介された、レベルセット法を利用する2D・3Dの形状・トポロジー最適化ツールです。

ScienceDirect

このため、FormOptはFireshapeの完全な代替品というより、異なる種類の形状最適化を得意とするツールと捉えるのが適切です。

## 2. 最大の違いは形状の表現方法

メッシュ変形

Fireshape：Moving Mesh

メッシュの節点を移動して境界形状を最適化します。境界の変形に合わせて内部節点も移動させ、メッシュ品質を維持します。

滑らかな外形修正、パッドの曲面形状の微調整などに向いています。

レベルセット

FormOpt：Level Set

固定領域上のレベルセット関数のゼロ等値面で形状境界を表現します。基本的にメッシュ自体を境界に合わせて動かす必要がありません。

新しい穴や領域の形成など、形状の位相変化を扱う問題に向いています。ただし位相変化の実現性は数値手法にも依存します。

Fireshapeは、形状設計変数として有限要素の変位場だけでなく、B-splineや粗い制御メッシュも使用できます。さらに、Laplace型・弾性型の正則化によって、滑らかなメッシュ更新を行う機能があります。

これらが統合されていることが、Fireshapeの大きな価値です。

Springer Nature Link

## 3. DOLFINx-Adjointが登場しても、形状最適化の課題が残る理由

ここは密度法トポロジー最適化との重要な違いです。

密度法では、固定された計算領域 $\Omega$ 上で、密度 $\rho$ を変更します。

$$J=J(u(\rho),\rho)$$

一方、形状最適化では計算領域自体が設計変数によって変わります。

$$\Omega(m)=T_m(\Omega_0)$$

$$J=J(u(\Omega(m)),\Omega(m))$$

したがって、形状感度には、PDEの解の変化だけでなく、積分領域・境界・幾何学的変換の変化も含めなければなりません。

UFLには形状微分のための機能があります。FEniCSxでもそれを利用して形状感度を計算すること自体は可能です。

FEniCS Project

しかし、UFLによる形状微分と、DOLFINx-AdjointによるPDE随伴計算を、Fireshapeのように一体化する機能は、まだ十分に確立されたものとは確認できません。

実際、現行のDOLFINx-Adjointの公式デモにはSIMP最適化、境界値制御、サブメッシュ連成などがありますが、メッシュ節点座標を制御変数とする自動形状最適化のデモは掲載されていません。

dxa

つまり、FEniCSxでも実現可能ではあるものの、独自に実装・検証する範囲がFireshapeより広いと考えます。

## 4. FEniCSx側の形状最適化ツール

![Have a try with our open-source software: FEniTop — FEniCSx-based topology optimization! FEniTop supports 2D and 3D topology optimization with parallel computing, and it makes topology optimization… | Yingqi Jia](https://images.openai.com/static-rsc-4/SCAJ-7y5qmDBiRGoh0Xc8p0ikbiqqYdsVJHLHCHVoN4C4NeGNYK7AdJacIeiGNo82tMuG20TprqUuLs2s_PUceo3wW_qro8KJJLOhj-BuH3aw9mxddNQb0LBW-nKvo-ayN2VxL7HsWmkzc7HFnpu51G_vojcB7QSxGtLtqpcrn0?purpose=inline)

[FormOpt](https://github.com/JD26/FormOpt?utm_source=chatgpt.com)

FEniCSxを使用したレベルセット型形状・トポロジー最適化ツール。構造、熱、逆問題などの例があり、MPI並列計算にも対応しています。

注意：GitHubのREADMEではFEniCSx 0.9対応とされ、0.10への対応を開発中です。現在の0.11環境ですぐ利用できるわけではありません。

JD26/FormOpt · GitHub

![7.1 Shape optimization via the shape derivative in NGSolve — NGS-Py 6.2.2105 documentation](https://images.openai.com/static-rsc-4/Nkbp9AHj6YaoktAbtu0QxNXL-x_E3BB2F9r2CDEYnouOwMqIS23H18cMyn2EUWg5NA1NU5sp_qh5RtkzWybwbolpshXKT_PIxi706jd3ymu3PldTTIdBiPKQ5tgT7wwo4yqr0wKVcVBMgfDifPKcj2OyWrFma7MzQyeqou3IdzE?purpose=inline)

[OptiCut](https://github.com/Amina-ELB/OptiCut?utm_source=chatgpt.com)

FEniCSxベースで、レベルセット法、CutFEM、Ersatz材料法を利用する形状最適化フレームワーク。構造のコンプライアンスや応力に関する最適化例があります。

一般的なPDE制約付き形状最適化ツールというより、構造解析に重点があります。

OptiCut 1 documentation

なお、形状最適化で有名な [cashocs](https://github.com/sblauth/cashocs?utm_source=chatgpt.com) もありますが、これは現状では旧FEniCS（dolfin 2019.1）を対象としており、FEniCSxには対応していません。

GitHub

## 5. 現在開発している軸受最適化にはどう影響するか

ここは非常に重要ですが、軸受の形状を最適化するからといって、必ずしもFireshapeのような形状最適化フレームワークが必要になるわけではありません。

例えば、ジャーナル軸受のReynolds方程式では、

$$\nabla\cdot\left(\frac{h^3}{12\mu}\nabla p\right) = \nabla\cdot\left(\frac{h\boldsymbol U}{2}\right)$$

のように、油膜厚さ $h$ が方程式の係数として現れます。

この場合、テクスチャ深さや配置を設計変数として $h$ を変化させても、計算メッシュそのものを変形させる必要はありません。

したがって、これは幾何形状を変更する最適化ではありますが、数値実装上は固定メッシュ上の係数最適化として扱えます。

この場合、FEniCSx + DOLFINx-Adjointでも比較的容易に取り組めるはずです。

一方、パッド全体の輪郭を変える、冷却溝の実際の3次元形状を変更する、流体領域の境界を移動するといった問題では、真の形状最適化が重要になります。

|   最適化対象   |   推奨するアプローチ   |
| --- | --- |
|   軸受表面のテクスチャ深さ・配置   |   固定メッシュ・係数最適化   |
|   油膜厚さ分布   |   固定メッシュ・係数最適化   |
|   パッド内部の材料分布   |   密度法トポロジー最適化   |
|   パッドの外形・曲面形状   |   Moving Mesh型形状最適化   |
|   冷却流路の生成・配置   |   レベルセット法やトポロジー最適化   |
|   冷却ノズルの位置・角度   |   パラメトリック形状最適化   |
|   冷却ノズルの自由形状   |   CFD側の形状最適化・随伴法   |

OpenFOAMやDAFoamを使う冷却ノズル最適化では、CFD側の形状感度まで必要になるため、Fireshapeがあれば全て解決するというものでもありません。

## 6. 私の評価

今回の話を含めて整理すると、FiredrakeとFEniCSxには、まだ次のような差があると思います。

Firedrakeが有利な部分

* Fireshapeを利用したMoving Mesh型形状最適化
* メッシュ座標を設計変数とする自動随伴法
* 形状変形・正則化・制約付き最適化の統合
* PDE制約付き形状最適化の実績

FEniCSxが魅力的な部分

* `dolfinx-adjoint` による密度法や係数最適化
* FormOpt、OptiCutなどのレベルセット型最適化
* GmshやOpenFOAMとの連携
* 標準的な環境構築・依存関係の管理

現在の研究であれば、私は次のように判断します。

ジャーナル軸受のテクスチャ最適化が中心なら、Fireshapeの不在はFEniCSxへの移行を妨げる大きな理由にはなりません。

しかし、将来的にティルティングパッドの自由曲面や固体・流体境界を含む本格的な形状最適化を行う場合は、Fireshapeに相当する機能がないことは明確なデメリットです。

そのため、FEniCSxへの全面移行を決める前に、`dolfinx-adjoint` でメッシュ座標に関する形状感度を求め、Taylor testで検証する小規模な実験を行う価値が高いと思います。

特に、設計変数としてメッシュ節点座標を扱う場合に、どこまでDOLFINx-Adjointが計算履歴を追跡できるのかが、Fireshapeとの機能差を見極める重要なポイントです。