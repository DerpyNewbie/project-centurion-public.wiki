# devlog #1 - なんでこんなの書いてるかって? (あんまりない)進捗をあるように見せるためさ!

ということで始まりましたdevlog第一回! 今回は `Gun System` の仕様や進捗等, 解説していくよ!

## そもそも Gun System って何するのが目的なん? (要件定義)

Gun System は
- 銃の両手持ち
- 弾の発射
- その他銃固有の特殊機能
  - ボルトアクション
  - スライドコッキング
  - etc

をVRChat内に実装することが目的のシステムだよ!

... ただこれらを考えなしに実装して行ったせいで, 今パフォーマンスが最悪なことになっちゃってるよ...!

## どうしてパフォーマンス最悪になっちゃったの? (基本設計)

まずパフォーマンスの話をするに当たって, 前提の知識を説明しますね

### 大体どんな感じで重くなるの?

Udon Programでの開発に当たって、動作を重くさせる要因として大きく3つありまして

- ①. Update, FixedUpdate系の毎フレーム呼ばれる処理
- ②. UdonBehaviour(以下UB)から別UBを呼ぶような処理
- ③. そもそものUB Componentの数

になります

### じゃあ今どんな感じなの? (現時点での設計)

今現在の設計では, 一つの箱の下に

- `Gun` (②)
- `GunBulletShooter` (②)
- `GunBehaviourWrapper` (②)
  - `GunBehaviour UB` (①, ②)
- `GunPositionHandleWrapper` (②)
  - `TwoHandedPositionHandle`, `OneHandedPositionHandle` (①, ②)
    - `GunHandle (as TriggerHandle)` (①, ②)
    - `GunHandle (as GripHandle)` (①, ②)
- `MaterialChangerWrapper` (②)
  - `MaterialChanger` 
- `Attachment` 
- `GunHaptic (as shooting haptic)`
- `GunHaptic (as pickup haptic)`
- `GunHaptic (as drop haptic)`
- `GunBaseAudio`
- `GunBehaviourAudio`

を実装し, それら全ては一度`Gun`を通して別の物へと`イベント`という形で呼び出すことになっています.

例: 

 	1. `GunHandle (as TriggerHandle)` のトリガーInput
 	2. `Gun#OnHandleTrigger` 
 	3. `GunBehaviourWrapper#TryShoot` 
 	4. `GunBehaviour UB#Shoot` 

これらの処理数を, 雑に計算すると

- 毎フレーム呼ばれる処理を持つUB = 4
- UBから別UBを呼ぶ処理を持つUB = 10
- UB Componentの数 = 17

全部合わせて

`4 + 10 + 17 = 31`  

なんですが...! 
これらのセットを, フィールド上に `40(センチのプレイヤーキャプ) * 7(現在の銃バリエーション)`, 複製して置くことになります! つまり...

`31 * 40 * 7 `  
`= 8680`  

ということで結構な処理数になること(正確な計算じゃないけど参照として)がわかると思います

### そんなやばい数どうやって治すの? (改善した設計)

これらは,

- そもそもLocalで使わない `Behaviour` や, `Attachment`, `MaterialChanger` 等を, 全ての銃に乗せてること
- 全て一度`Gun`を通していることで最適化を阻害していること
- 使用していない`GunHandle`が銃へ場所を動かすための計算を常にしていること

が問題だと認識しています.

そこで, 次の設計では, 

- `GunManager`
  - `LocalGun` (①, ②) 
    - `GunBehaviourBase` (②)
    - `GunHandle2(for BehaviourBase)` (②)
  - `RemoteGun` (①, ②)
    - `GunBulletShooter` (②)
    - `GunHandle2(as MainHandle)` (②)
      - `PickupNoObjectSync` (①, ②)
    - `GunHandle2(as SubHandle)` (②)
      - `PickupNoObjectSync` (①, ②)
  - `GunVariantData`
    - `GunBulletShooter (as property reference)` 

とし, UB Componentを最小限に抑え, RemoteとLocalの機能を分割し, 表示モデル数も最小限に抑えれる仕様としました.  
現在の見込みでは

- `GunManager` - 全ての`RemoteGun`, `LocalGun` を保持し, 管理するクラス * 1個
  - 毎フレームに呼ばれる処理を持つUB = 0
  - UBから別UBを呼ぶ処理を持つUB = 1 + 7(銃のバリエーションデータ \* 2) [注 1]
  - UB Componentの数 = 1 + 7(銃のバリエーションデータ \* 2) [注 1]

- `LocalGun` - Localのみの処理を受け持つクラス \* 2個 (プレイヤーの手の数. 3本ある人おる?)
  - 毎フレームに呼ばれる処理を持つUB = 1
  - UBから別UBを呼ぶ処理を持つUB = 3
  - UB Componentの数 = 3

- `RemoteGun` - Remote, Local両方の処理を受け持つクラス \* 40個 (プレイヤーキャプ)
  - 毎フレームに呼ばれる処理を持つUB = 3
  - UBから別UBを呼ぶ処理を持つUB = 6
  - UB Componentの数 = 6

[注 1] - 2倍になるのはバリエーションデータに, プロパティの参照として`GunBulletShooter`のインスタンスを一つ付けないといけないため.

さっきの例で計算すると,

`GameManager: 0 + (1 + (7 * 2)) + (1 + (7 * 2)) = 30`  
`LocalGun: (1 + 3 + 3) * 2 = 14`  
`RemoteGun: (3 + 6 + 6) * 40 = 600`  
`Sum: 30 + 14 + 600 `  
	`= 644`  

と, 大幅なパフォーマンス向上が見込めるかなってところがわかるかなと...!

## ほーん, で, いまどれぐらいできてるん?

端的に言うと70%ぐらい!  
細かく言うと

- 設計のベースは出来てる
- 10% - GunManager, RemoteGunの処理はほぼ完成 (元々あるコードの再利用が出来た)
- 20% - 残るはLocalGunと特殊機能(コッキング)等の実装のみ (こっちは細々した最適化等が残ってるから再利用が難しい)

ってことで乞うご期待!

## まとめ

- 今の設計はえぐい重い
- 新しい設計はえぐい軽い... かもしれない(雑計算で約90%のパフォーマンス向上(!?!!!?!??www??///?/111??!/1))
- 70%ぐらいできてるからあともう一週間ぐらい待ってね!

## あとがき

今回これ書いた最大の理由は**2週間も見える進捗がなかったこと**です... (ほんと遅くてごめんなさい)
ついでに今考えてる設計を文章に出せたら開発もっとスピードアップ出来ないかなっていう理由で書いてたりもするんですが...!

初めてこんなに長い文章書いたけどどうだろう... わかりやすかったかな... *てかそもそも読んでます...? 誰か読んでます...? ちゃんと読んでくれてますか(小声)...?* んまぁ誰も読んでないよね... こんな文章読む人なんて居ないよね... そうだよね... ()

っていうのはおいておいて... 読んでくれてて開発の興味持ってくれたら嬉しいのです! 
さぁ今すぐUdonSharpを勉強して一緒に開発をしよう! さぁ! おら! やれ! やるんだよぉ!		- Newbie

P.S.
​	書いたの朝の4時なので深夜テンションです. よろしくおねがいします.

​	P.P.S (from Gelato)
​		早起きしないといけないのにこんな時間まで書いてるの草

