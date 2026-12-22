# makelet SDK v1 の説明（1.5.0）

makelet で公開するアプリから、データやファイルを保存するための SDK の説明です。アプリの HTML で `<script src="https://makelet.dev/sdk/v1.js"></script>` を読み込むと、`makelet` から使えます。ここに無い関数は使わないでください。

## kv（キーと値）

### `makelet.kv.get(key, fallback = null)`

キーに保存した値を読みます。まだ保存していないときは fallback を返します（エラーにはなりません）。だれでも読めます。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `key` | 文字列 | （省けない） | 保存する名前（キー）。1〜128文字 |
| `fallback` | なんでも | `null` | 値が無いときに返す値 |

戻り値：保存した値（文字・数・true/false・配列・オブジェクト・null）。無ければ fallback

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | key が文字列でない、または空の文字列 |
| `validation_failed` | key が128文字より長い、または改行などの見えない文字を含む |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

例：

```html
<p>いちばんの記録：<span id="best">読み込み中…</span></p>
<script>
  async function showBest() {
    const best = document.querySelector('#best');
    try {
      const score = await makelet.kv.get('best', 0);
      best.textContent = score + ' 点';
    } catch (err) {
      best.textContent = err.message;
    }
  }
  showBest();
</script>
```

### `makelet.kv.set(key, value)`

キーに値を保存します。同じキーがあれば上書きします。kv はアプリの設定など、作った人が決める値に使います。kv の権限は初めは「見るだけ」なので、閲覧者（アプリを見る人）のページからは書けません。閲覧者に書かせるデータはコレクションに入れます。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `key` | 文字列 | （省けない） | 保存する名前（キー）。1〜128文字 |
| `value` | JSON にできる値 | （省けない） | 保存する値。文字・数・true/false・配列・オブジェクト・null。undefined や関数は保存できません |

戻り値：なし（undefined）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | key が文字列でない、または空の文字列 |
| `validation_failed` | key が128文字より長い、または改行などの見えない文字を含む |
| `sdk.invalid_argument` | value が undefined や関数など、JSON にできない値 |
| `payload_too_large` | value が100KBより大きい |
| `data.permission_denied` | kv の権限が「見るだけ」（初め）。「見る・足す」では、まだ無いキーにしか書けない |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 値1つは100KBまで
- 書き込みは1アプリでおおよそ10秒に100回まで

例：

```html
<input id="title" placeholder="アプリの題名">
<button id="save">保存</button>
<p id="msg"></p>
<script>
  document.querySelector('#save').addEventListener('click', async () => {
    const msg = document.querySelector('#msg');
    msg.textContent = '保存中…';
    try {
      await makelet.kv.set('title', document.querySelector('#title').value);
      msg.textContent = '保存しました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });
</script>
```

### `makelet.kv.remove(key)`

キーと値を消します。無いキーを消してもエラーになりません。閲覧者のページから消すには、kv の権限を「見る・足す・変える・消す」にする必要があります。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `key` | 文字列 | （省けない） | 保存する名前（キー）。1〜128文字 |

戻り値：なし（undefined）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | key が文字列でない、または空の文字列 |
| `validation_failed` | key が128文字より長い、または改行などの見えない文字を含む |
| `data.permission_denied` | kv の権限が「見る・足す・変える・消す」でない |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 書き込みは1アプリでおおよそ10秒に100回まで

例：

```html
<button id="reset">記録を消す</button>
<p id="msg"></p>
<script>
  document.querySelector('#reset').addEventListener('click', async () => {
    const msg = document.querySelector('#msg');
    try {
      await makelet.kv.remove('best');
      msg.textContent = '消しました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });
</script>
```

## コレクション（記録の一覧）

### `makelet.db.collection(name)`

名前を付けたコレクション（記録の一覧）を使うための入れ物を返します。この関数は通信しません。返ってきたものの add・list・get・update・remove を呼ぶと通信します。権限はコレクションごとに管理画面の「データ」で決めます（初めは「見るだけ」）。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `name` | 文字列 | （省けない） | コレクションの名前。英数字・_・- の1〜64文字（例：posts） |

戻り値：`{ add, list, get, update, remove, onChange }` を持つオブジェクト

上限：
- 名前は英数字・_・- の1〜64文字

例：

```html
<script>
  const posts = makelet.db.collection('posts');
  // このあと posts.add(...) や posts.list(...) のように使う
</script>
```

### `makelet.db.collection(name).add(data)`

記録を1つ足します。閲覧者のページから足すには、そのコレクションの権限を「足すだけ」「見る・足す」「見る・足す・変える・消す」のどれかにする必要があります。「足すだけ」にしたコレクションは、見る人が足せますが、入った記録はほかの見る人には読めません（問い合わせ・申し込みのフォームに使います。作った人は管理画面の「データ」で見ます）。id・createdAt・updatedAt・ownerId は makelet が付ける名前なので、data に入れても保存されません。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `data` | オブジェクト | （省けない） | 保存する項目（例：`{ title: 'はじめて', body: 'こんにちは' }`） |

戻り値：作った記録の ID（`rec_` で始まる文字列）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | コレクションの名前が空の文字列 |
| `validation_failed` | コレクションの名前が決まり（英数字・_・- の1〜64文字）に合わない |
| `validation_failed` | data がオブジェクトでない（配列や文字など） |
| `sdk.invalid_argument` | data に関数など、JSON にできない値がある |
| `payload_too_large` | 記録1つが100KBより大きい |
| `data.permission_denied` | コレクションの権限が「見るだけ」（初め） |
| `member.login_required` | 会員の権限のコレクションに、ログインしていない人が書こうとした |
| `quota_exceeded` | アプリに保存できるデータの量がいっぱい |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 記録1つは100KBまで
- 書き込みは1アプリでおおよそ10秒に100回まで

例：

```html
<form id="form">
  <input id="body" placeholder="ひとこと">
  <button>送る</button>
</form>
<p id="msg"></p>
<script>
  const posts = makelet.db.collection('posts');
  document.querySelector('#form').addEventListener('submit', async (e) => {
    e.preventDefault();
    const msg = document.querySelector('#msg');
    msg.textContent = '保存中…';
    try {
      await posts.add({ body: document.querySelector('#body').value });
      msg.textContent = '送りました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });
</script>
```

### `makelet.db.collection(name).list({ orderBy, desc, limit, cursor, mine })`

記録をまとめて読みます。何も指定しないと、古い順に100件です。続きがあるときは、返ってきた配列の nextCursor を cursor に渡して続きを読みます。条件で絞り込む機能はありません。読んだ配列を JavaScript で絞り込んでください。だれでも読めます。権限が「足すだけ」のコレクションは読めません。ログインした会員が mine: true で自分の足した記録を読むときだけ読めます。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `orderBy` | 'createdAt' か 'updatedAt' | `'createdAt'` | 並べる順のもと。createdAt は作った日時、updatedAt は変えた日時 |
| `desc` | true / false | `false` | true なら新しい順 |
| `limit` | 数 | `100` | 1回に読む数。1〜100 |
| `cursor` | 文字列 か null | `null` | 続きを読むときに、前の結果の nextCursor を渡す |
| `mine` | true / false | `false` | true なら、ログインしている会員が自分で足した記録だけを読む（会員ログインがオンのアプリだけ。makelet.auth） |

戻り値：記録の配列。配列に nextCursor（続きを読むための文字列。続きが無ければ null）が付く。記録は `{ id, createdAt, updatedAt, ...保存した項目 }` の平らな形（`post.title` のように読む。`post.data.title` ではない）。ログインした会員が足した記録には、足した会員の ID の `ownerId`（`mbr_` で始まる文字列。1.2 から）も付く。会員でない人が足した記録には付かない

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | コレクションの名前が空の文字列 |
| `validation_failed` | コレクションの名前が決まり（英数字・_・- の1〜64文字）に合わない |
| `validation_failed` | limit が1〜100の整数でない、orderBy や cursor が正しくない、mine が true / false でない |
| `data.permission_denied` | コレクションの権限が「足すだけ」（`err.details.reason` が `'add_only'`）。会員ログインがオンのアプリでログインした会員の mine: true だけは読める |
| `member.login_required` | 会員だけが読めるコレクションや mine: true を、ログインしていない人が読んだ |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 1回に100件まで
- 一定の間隔で何度も呼ぶときは、5秒以上あける

例：

```html
<ul id="list"></ul>
<script>
  async function showPosts() {
    const ul = document.querySelector('#list');
    try {
      const posts = await makelet.db.collection('posts').list({ orderBy: 'createdAt', desc: true, limit: 20 });
      ul.textContent = '';
      for (const post of posts) {
        const li = document.createElement('li');
        li.textContent = post.body;
        ul.append(li);
      }
    } catch (err) {
      ul.textContent = err.message;
    }
  }
  showPosts();
</script>
```

### `makelet.db.collection(name).get(id)`

ID を指定して、記録を1つ読みます。無いときは null を返します（エラーにはなりません）。一覧から1件を開くページで使います。だれでも読めます。権限が「足すだけ」のコレクションは、ログインした会員が自分の足した記録を読むときだけ読めます（ほかの人の記録は null）。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `id` | 文字列 | （省けない） | 記録の ID（add の戻り値や、記録の id） |

戻り値：記録1つ。無ければ null。記録は `{ id, createdAt, updatedAt, ...保存した項目 }` の平らな形（`post.title` のように読む。`post.data.title` ではない）。ログインした会員が足した記録には、足した会員の ID の `ownerId`（`mbr_` で始まる文字列。1.2 から）も付く。会員でない人が足した記録には付かない

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | コレクションの名前が空の文字列 |
| `validation_failed` | コレクションの名前が決まり（英数字・_・- の1〜64文字）に合わない |
| `sdk.invalid_argument` | id が文字列でない、または空の文字列 |
| `data.permission_denied` | コレクションの権限が「足すだけ」で、会員ログインがオンでない（`err.details.reason` が `'add_only'`） |
| `member.login_required` | 会員だけが読めるコレクションや、「足すだけ」のコレクションを、ログインしていない人が読んだ（会員ログインがオンのアプリ） |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

例：

```html
<!-- ページの URL の ?id=... で開く記録を決める -->
<h2 id="title"></h2>
<p id="body"></p>
<script>
  async function showPost() {
    const id = new URLSearchParams(location.search).get('id');
    if (!id) return;
    try {
      const post = await makelet.db.collection('posts').get(id);
      if (!post) {
        document.querySelector('#title').textContent = '見つかりませんでした';
        return;
      }
      document.querySelector('#title').textContent = post.title;
      document.querySelector('#body').textContent = post.body;
    } catch (err) {
      document.querySelector('#title').textContent = err.message;
    }
  }
  showPost();
</script>
```

### `makelet.db.collection(name).update(id, patch)`

記録の一部を変えます。patch に入れた項目だけを差し替え、ほかの項目はそのまま残します（1段目だけ。入れ子のオブジェクトは丸ごと差し替え）。項目を消すときは null を入れます。閲覧者のページから変えるには、権限を「見る・足す・変える・消す」にする必要があります。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `id` | 文字列 | （省けない） | 変える記録の ID |
| `patch` | オブジェクト | （省けない） | 差し替える項目（例：`{ likes: 3 }`） |

戻り値：変えたあとの記録。記録は `{ id, createdAt, updatedAt, ...保存した項目 }` の平らな形（`post.title` のように読む。`post.data.title` ではない）。ログインした会員が足した記録には、足した会員の ID の `ownerId`（`mbr_` で始まる文字列。1.2 から）も付く。会員でない人が足した記録には付かない

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | コレクションの名前が空の文字列 |
| `validation_failed` | コレクションの名前が決まり（英数字・_・- の1〜64文字）に合わない |
| `sdk.invalid_argument` | id が文字列でない、または patch に JSON にできない値がある |
| `validation_failed` | patch がオブジェクトでない |
| `not_found` | その ID の記録が無い |
| `payload_too_large` | 変えたあとの記録が100KBより大きい |
| `data.permission_denied` | コレクションの権限が「見る・足す・変える・消す」でない |
| `member.login_required` | 会員の権限のコレクションに、ログインしていない人が書こうとした |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 記録1つは100KBまで

例：

```html
<!-- ページの URL の ?id=... の記録に「いいね」を足す -->
<button id="like">いいね</button>
<span id="count"></span>
<script>
  const posts = makelet.db.collection('posts');
  const id = new URLSearchParams(location.search).get('id');
  document.querySelector('#like').addEventListener('click', async () => {
    const count = document.querySelector('#count');
    try {
      const post = await posts.get(id);
      if (!post) {
        count.textContent = '見つかりませんでした';
        return;
      }
      const updated = await posts.update(id, { likes: (post.likes || 0) + 1 });
      count.textContent = updated.likes;
    } catch (err) {
      count.textContent = err.message;
    }
  });
</script>
```

### `makelet.db.collection(name).remove(id)`

記録を1つ消します。無い記録を消してもエラーになりません。閲覧者のページから消すには、権限を「見る・足す・変える・消す」にする必要があります。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `id` | 文字列 | （省けない） | 消す記録の ID |

戻り値：なし（undefined）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | コレクションの名前が空の文字列 |
| `validation_failed` | コレクションの名前が決まり（英数字・_・- の1〜64文字）に合わない |
| `sdk.invalid_argument` | id が文字列でない、または空の文字列 |
| `data.permission_denied` | コレクションの権限が「見る・足す・変える・消す」でない |
| `member.login_required` | 会員の権限のコレクションに、ログインしていない人が書こうとした |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

例：

```html
<!-- ページの URL の ?id=... の記録を消す -->
<button id="delete">この記録を消す</button>
<p id="msg"></p>
<script>
  document.querySelector('#delete').addEventListener('click', async () => {
    const id = new URLSearchParams(location.search).get('id');
    const msg = document.querySelector('#msg');
    try {
      await makelet.db.collection('posts').remove(id);
      msg.textContent = '消しました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });
</script>
```

### `makelet.db.collection(name).onChange(callback, { mine, onError })`

コレクションの記録が足されたり、変わったり、消されたりしたときに、すぐ知らせてもらう関数です（1.5 から）。チャットや、みんなで使う一覧に使います。最初に list で読んで画面に出し、onChange で届いた変化を画面に足していきます。`{ type: 'reset' }` が届いたら、知らせを取りこぼした可能性があるので list で読み直します。読む権限の無いコレクションや記録の知らせは届きません。作者のプランによっては使えず、そのときは onError に realtime.not_allowed が届きます。onChange は例外を投げません。エラーは onError に届きます（onError が無いときはブラウザのコンソールに出ます）。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `callback` | 関数 | （省けない） | 変わったときに呼ばれる関数。`{ type: 'add', record }`（足された）・`{ type: 'update', record }`（変わった）・`{ type: 'remove', id }`（消された）・`{ type: 'reset' }`（list で読み直す）のどれかを受け取る。record は list と同じ平らな形 |
| `mine` | 真か偽 | `false` | true にすると、ログインした会員が自分で足した記録の知らせだけが届く |
| `onError` | 関数 | `なし` | つながらないときに、MakeletError を受け取る関数。画面に err.message を出すのに使う |

戻り値：知らせを止める関数。呼ぶと、そのあとは callback が呼ばれない。何度呼んでもよい

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | コレクションの名前が空の文字列（onError に届く） |
| `validation_failed` | コレクションの名前が決まり（英数字・_・- の1〜64文字）に合わない（onError に届く） |
| `sdk.invalid_argument` | callback が関数でない（onError に届く） |
| `realtime.not_allowed` | 作者のプランでは、この機能が使えない |
| `realtime.unavailable` | makelet がこの機能を一時的に止めている |
| `realtime.too_many_connections` | このアプリにつながっている人が多すぎる。SDK が少し待ってつなぎ直し、3回続けて断られたとき |
| `data.permission_denied` | コレクションの権限が「足すだけ」などで、読めない |
| `member.login_required` | 会員だけが読めるコレクションや mine: true を、ログインしていない人が使った |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外で呼んだ |

上限：
- 1つのアプリにつながっていられる人の数には上限がある（作者のプランによる）
- 同じページで同じコレクションに何回 onChange を呼んでも、つながりは1つにまとめる

例：

```html
<ul id="list"></ul>
<p id="msg"></p>
<script>
  const posts = makelet.db.collection('posts');
  const ul = document.querySelector('#list');
  const items = new Map(); // id → 記録

  function render() {
    ul.textContent = '';
    for (const post of items.values()) {
      const li = document.createElement('li');
      li.textContent = post.body;
      ul.append(li);
    }
  }

  async function load() {
    try {
      const records = await posts.list({ limit: 50 });
      items.clear();
      for (const post of records) items.set(post.id, post);
      render();
    } catch (err) {
      document.querySelector('#msg').textContent = err.message;
    }
  }

  // 最初に list で読み、onChange で届いた変化を足していく
  load();
  posts.onChange((change) => {
    if (change.type === 'add' || change.type === 'update') items.set(change.record.id, change.record);
    if (change.type === 'remove') items.delete(change.id);
    if (change.type === 'reset') return load(); // 取りこぼしたかもしれないので読み直す
    render();
  }, {
    onError: (err) => { document.querySelector('#msg').textContent = err.message; },
  });
</script>
```

## ファイル（画像・PDF）

### `makelet.files.upload(file, { resize, exif, location, folder })`

画像や PDF をアップロードします。画像は、ブラウザの中で向きを直し、撮った場所などの写真の情報（EXIF）を消してから送ります。閲覧者のページから送るには、ファイルの権限を「見る・上げる」か「見る・上げる・消す」にする必要があります。データに保存するときは、url ではなく path を保存します（アプリの URL を変えても使えるため）。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `file` | File、File の配列、FileList | （省けない） | `<input type="file">` で選んだファイル。1つでも、`input.files` のまとまりでもよい |
| `resize` | true / false | `true` | true なら画像の長い辺を2048px に縮める。false でも向きの直しと写真の情報（EXIF）の削除は行い、5MB の上限も同じ |
| `exif` | true / false | `false` | true なら、撮った日時・機種・元の大きさを結果の exif に入れる |
| `location` | true / false | `false` | exif: true と一緒のときだけ効く。撮った場所（緯度・経度）を結果に入れる。入れる前に、閲覧者に「渡してもいいですか？」と確かめる。断られたら location は null |
| `folder` | 文字列 | `なし` | 入れるフォルダの名前（英数字と _ - の64文字まで。例：`receipts`）。省くとフォルダなし。会員だけに見せる画像や PDF は、名前を付けたフォルダに入れ、管理画面でそのフォルダの権限を選ぶ |

戻り値：file が1つなら結果1つ、配列や FileList なら結果の配列。結果は `{ id, url, path, name, contentType, bytes, width, height, uploadedBy, folder, createdAt }`（folder は 1.4 から。フォルダなしは空の文字列）。会員が上げたファイルには `ownerId`（会員の ID）も付く。exif: true のときは `exif: { takenAt, camera, originalWidth, originalHeight, location }` も付く（分からない項目は null。PDF は exif が null）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | file が File・File の配列・FileList でない。folder の名前が正しくない |
| `validation_failed` | 1回に10個より多く送ろうとした（何も送らない） |
| `files.unsupported_type` | 使えない形式のファイルがある（何も送らない）。使えるのは JPEG・PNG・WebP・PDF と、ブラウザが読めれば HEIC |
| `payload_too_large` | 縮めたあとの画像が5MB、PDF が10MB より大きい |
| `files.broken` | ファイルが壊れている |
| `files.dimensions_too_large` | 画像の縦や横が大きすぎる |
| `files.blocked` | アップロードできないファイル |
| `data.permission_denied` | ファイルの権限が「見るだけ」（初め）。名前を付けたフォルダの権限で上げられない |
| `member.login_required` | 会員だけが上げられるフォルダに、ログインしていない人が上げようとした |
| `quota_exceeded` | ファイルを保存できる量がいっぱい |
| `maintenance` | makelet がアップロードを止めている |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 1回に10個まで
- 画像は縮めたあとで5MB まで、PDF は10MB まで
- 画像の長い辺は2048px（resize: true のとき）
- 途中で失敗したら残りは送らない。それまでに送れた分は err.details.uploaded に入る

例：

```html
<input type="file" id="photo" accept="image/*">
<p id="msg"></p>
<img id="preview" alt="" width="200">
<script>
  document.querySelector('#photo').addEventListener('change', async (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const msg = document.querySelector('#msg');
    msg.textContent = 'アップロード中…';
    try {
      const result = await makelet.files.upload(file);
      document.querySelector('#preview').src = result.path;
      msg.textContent = 'アップロードしました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });
</script>
```

### `makelet.files.list({ limit, cursor, folder })`

アップロードしたファイルの一覧を、古い順に読みます。何も指定しないと100件です。続きは nextCursor を cursor に渡して読みます。1つのフォルダのファイルだけを返します。フォルダなしのファイルはだれでも読めます。名前を付けたフォルダは、そのフォルダの権限で見られる人だけが読めます（「自分のものだけ見る」なら、ログインしている会員が上げたファイルだけ）。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `limit` | 数 | `100` | 1回に読む数。1〜100 |
| `cursor` | 文字列 か null | `null` | 続きを読むときに、前の結果の nextCursor を渡す |
| `folder` | 文字列 | `なし` | 読むフォルダの名前。省くとフォルダなしのファイル |

戻り値：ファイルの配列（nextCursor 付き）。1つずつの形は files.upload の結果と同じ（exif は無い）

| 起きるエラーの code | いつ |
|---|---|
| `validation_failed` | limit が1〜100の整数でない、cursor が正しくない |
| `sdk.invalid_argument` | folder の名前が正しくない |
| `member.login_required` | 会員だけが読めるフォルダを、ログインしていない人が読んだ |
| `data.permission_denied` | 読めないフォルダを読んだ（ラベルの会員だけのフォルダなど） |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

上限：
- 1回に100件まで

例：

```html
<div id="gallery"></div>
<script>
  async function showGallery() {
    const gallery = document.querySelector('#gallery');
    try {
      const files = await makelet.files.list({ limit: 20 });
      for (const f of files) {
        const img = document.createElement('img');
        img.src = f.path;
        img.alt = '';
        img.width = 120;
        gallery.append(img);
      }
    } catch (err) {
      gallery.textContent = err.message;
    }
  }
  showGallery();
</script>
```

### `makelet.files.remove(id)`

ファイルを1つ消します。閲覧者のページから消すには、ファイルの権限を「見る・上げる・消す」にする必要があります。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `id` | 文字列 | （省けない） | ファイルの ID（`fil_` で始まる。upload の結果や list の id） |

戻り値：なし（undefined）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | id が文字列でない、または空の文字列 |
| `not_found` | その ID のファイルが無い |
| `data.permission_denied` | ファイルの権限が「見る・上げる・消す」でない |
| `rate_limited` | 書き込みが多すぎる（1アプリでおおよそ10秒に100回まで）。1回だけ自動で待って送り直し、それでも混んでいるとき |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

例：

```html
<ul id="files"></ul>
<script>
  async function showFiles() {
    const ul = document.querySelector('#files');
    try {
      const files = await makelet.files.list({ limit: 20 });
      for (const f of files) {
        const li = document.createElement('li');
        const img = document.createElement('img');
        img.src = f.path;
        img.alt = '';
        img.width = 80;
        const button = document.createElement('button');
        button.textContent = '消す';
        button.addEventListener('click', async () => {
          try {
            await makelet.files.remove(f.id);
            li.remove();
          } catch (err) {
            li.append(err.message);
          }
        });
        li.append(img, button);
        ul.append(li);
      }
    } catch (err) {
      ul.textContent = err.message;
    }
  }
  showFiles();
</script>
```

## 外部サービスの呼び出し（makelet.fetch）

### `makelet.fetch(name, { path, method, query, headers, body })`

外のサービス（API）を呼びます。APIキーはコードに書かず、アプリの管理画面の「APIキー」で名前を付けて登録しておきます。makelet が、登録したキーを付けて、登録した送り先にだけ送ります。キーはアプリのコードにも閲覧者のブラウザにも渡りません。戻り値はブラウザの `fetch` と同じ普通の `Response` です。外のサービスが返したエラー（`res.ok` が false）も `Response` で返ります。makelet が送るのを断ったときだけ `MakeletError` になります。18歳以上の人のアカウントのアプリだけで使えます。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `name` | 文字列 | （省けない） | 管理画面で登録した APIキーの名前。英大文字で始め、英大文字・数字・_ の2〜64文字（例：`OPENAI_KEY`） |
| `path` | 文字列 | （省けない） | 送り先のパス。/ で始める（例：`/v1/chat/completions`）。`?` から後ろのクエリを含めてもよい。送り先のホスト（`https://api.openai.com` など）は書かない |
| `method` | 'GET'・'POST'・'PUT'・'PATCH'・'DELETE' | `'GET'（body があれば 'POST'）` | 外のサービスへの送り方 |
| `query` | オブジェクト | `なし` | クエリにする名前と値（値は文字列）。path のクエリに足す |
| `headers` | オブジェクト | `なし` | 足すヘッダーの名前と値（値は文字列）。20個まで。`Authorization` や `Cookie` などは送られない（キーは makelet が付ける） |
| `body` | JSON にできる値 か 文字列 | `なし` | オブジェクトや配列は JSON にして送る。文字列はそのまま送る。ファイル（Blob・FormData）は送れない。GET には付けられない |

戻り値：ブラウザの普通の `Response`。`res.ok`（成功なら true）、`res.status`（外のサービスの番号）、`await res.json()` や `await res.text()` で中身を読む。ヘッダーは `Content-Type` と `Retry-After` だけが読める

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | name の形が違う、path が / で始まらない、body がファイル、GET に body を付けた |
| `payload_too_large` | 送る中身が1MB より大きい |
| `validation_failed` | method・query・headers の形が違う、path が長すぎる |
| `secrets.not_allowed` | このアプリでは外のサービスを呼べない（アプリを作った人が18歳未満、生徒のアカウントなど） |
| `secrets.not_found` | その名前の APIキーが登録されていない |
| `secrets.limit_reached` | その APIキーの1日の回数（作った人が決める）を使い切った |
| `quota_exceeded` | アカウント全体の1日の回数を使い切った |
| `rate_limited` | 同じ閲覧者が短い間に呼びすぎた（初めは1人1分に10回）。1回だけ自動で待って送り直し、それでも多いとき。または同じ閲覧者がその日の分（アカウント全体の1日の回数の10分の1）を使い切ったとき（次の日の0時まで。送り直さない） |
| `secrets.upstream_failed` | 外のサービスにつながらなかった（送り直さない） |
| `secrets.upstream_timeout` | 外のサービスから60秒たっても返事が来なかった（送り直さない） |
| `secrets.check_blocked` | makelet が公開の前に自動でアプリを確かめている間に呼んだ（送らない） |
| `maintenance` | makelet が外のサービスの呼び出しを止めている |
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または120秒たっても返事が来ない（送り直さない） |

上限：
- 送る中身は1MB まで
- 返事を待つのは120秒まで（返ってきた中身を読む間も数える）
- 1日の回数は APIキーごとに作った人が決める。アカウント全体の1日の回数も別にある
- 閲覧者1人あたりの1分の回数は APIキーごとに作った人が決める（初めは10回）
- 閲覧者1人あたりの1日の回数は、アカウント全体の1日の回数の10分の1（最低10回）まで。作った人は変えられない

例：

```html
<input id="city" value="tokyo">
<button id="ask">天気を調べる</button>
<p id="weather"></p>
<script>
  document.querySelector('#ask').addEventListener('click', async () => {
    const weather = document.querySelector('#weather');
    weather.textContent = '調べています…';
    try {
      // WEATHER_KEY は管理画面の「APIキー」で登録した名前。キーそのものはコードに書かない
      const res = await makelet.fetch('WEATHER_KEY', {
        path: '/v1/forecast',
        query: { city: document.querySelector('#city').value },
      });
      if (!res.ok) {
        weather.textContent = '天気のサービスでエラーが起きました（' + res.status + '）';
        return;
      }
      const data = await res.json();
      weather.textContent = data.summary;
    } catch (err) {
      // makelet が断ったとき（回数を使い切ったなど）
      weather.textContent = err.message;
    }
  });
</script>
```

## 閲覧者のログイン（makelet.auth）

### `makelet.auth.user()`

いまログインしている会員（閲覧者）を調べます。ページを開くたびに呼んで、ログインしているかで画面を決めます。会員ログインがオフのアプリ（`makelet.auth.enabled` が false）では、通信せずに null を返します。表示名は `textContent` で画面に出します（HTML として入れない）。

戻り値：ログインしていれば `{ id, name, registeredAt, labels }`（id は会員の ID で `mbr_` で始まる文字列、name は表示名、registeredAt は登録した日時の文字列、labels は作者がその会員に付けたラベルの名前の配列で、付いていなければ空の配列。labels は 1.3 から）。ログインしていなければ null

| 起きるエラーの code | いつ |
|---|---|
| `sdk.network` | 通信できない、または時間内に返事が来ない |

例：

```html
<p id="who">読み込み中…</p>
<script>
  async function showUser() {
    const who = document.querySelector('#who');
    try {
      const user = await makelet.auth.user();
      // 表示名は textContent で出す（HTML として入れない）
      who.textContent = user ? user.name + ' さん、こんにちは' : 'ログインしていません';
    } catch (err) {
      who.textContent = err.message;
    }
  }
  showUser();
</script>
```

### `makelet.auth.login({ next, provider } = {})`

閲覧者に Google でログインしてもらいます。呼ぶと画面がログインのページへ移り、終わるとアプリのページに戻ってきます。画面が移るので、このあとに処理を書かないでください（Promise は解決しません）。戻ってきたことは知らせないので、ページを開くたびに `makelet.auth.user()` で確かめます。会員ログインは、アプリを作った人が管理画面の「会員」のタブでオンにしたアプリでだけ使えます。`makelet.auth.enabled` が true のときだけログインのボタンを出します。

| 引数 | 型 | 初期値 | 意味 |
|---|---|---|---|
| `next` | 文字列 | `いまのページのパスとクエリ` | ログインのあとに戻るページのパス（例：`/mypage.html`） |
| `provider` | 'google' | `'google'` | ログインの方法。いまは 'google' だけ |

戻り値：解決しない Promise（画面が移るため）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.invalid_argument` | provider が 'google' でない、または next が文字列でない |
| `member.not_enabled` | このアプリは会員ログインがオフ（`makelet.auth.enabled` が false） |

例：

```html
<button id="login" hidden>ログイン</button>
<script>
  const login = document.querySelector('#login');
  // 会員ログインがオンのアプリでだけボタンを出す
  login.hidden = !makelet.auth.enabled;
  login.addEventListener('click', () => {
    // 画面がログインのページへ移る。このあとに処理を書かない
    makelet.auth.login();
  });
</script>
```

### `makelet.auth.logout()`

ログアウトします。画面は移りません。終わったら、アプリが画面を作り直します（ログインのボタンを出すなど）。会員をやめる窓口とログアウトは、`/_makelet/member` のページ（「アカウント」のリンク）にもあります。

戻り値：undefined（終わったら解決する Promise）

| 起きるエラーの code | いつ |
|---|---|
| `sdk.not_on_makelet` | makelet で公開したアプリのページの外（自分のパソコンで開いたファイルなど）で呼んだ |
| `sdk.network` | 通信できない、または時間内に返事が来ない |

例：

```html
<button id="logout">ログアウト</button>
<p id="msg"></p>
<script>
  document.querySelector('#logout').addEventListener('click', async () => {
    const msg = document.querySelector('#msg');
    try {
      await makelet.auth.logout();
      msg.textContent = 'ログアウトしました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });
</script>
```

## 使い方の例

### はじめに

ページの `<head>` に次の1行を入れると、`window.makelet` が使えるようになります。

`<script src="https://makelet.dev/sdk/v1.js"></script>`

- 関数はすべて Promise を返します。`await` で待ちます。`await` は `async` を付けた関数の中に書きます（ふつうの `<script>` では、関数の外に `await` を書けません）
- 失敗すると `MakeletError` を投げます。`try { ... } catch (err) { ... }` で受け取り、`err.message` をそのまま画面に出します。`err.message` は閲覧者に見せてよい、平易な日本語です
- 保存や読み込みには少し時間がかかります。その間は「保存中」「読み込み中」と画面に出します
- makelet で公開したアプリのページ（本公開・テスト公開・プレビュー）の中でだけ動きます。自分のパソコンで開いたファイルや AI のチャットの中の表示では `sdk.not_on_makelet` になるので、プレビューで試します
- 閲覧者（アプリを見る人）が書けるかどうかは、アプリの管理画面の「データ」「ファイル」で決める権限で決まります。初めはどれも「見るだけ」で、閲覧者は読むだけです
- Cookie（`document.cookie`）は使いません。makelet ではほかのアプリにも届くことがあります。残したいデータは `makelet.kv` などで保存します。どうしても使うときは、名前を `__Host-` で始め、`Secure` と `Path=/` を付け、`domain` は付けません
- 下の例は、どれも SDK を読み込んだページの `<body>` にそのまま貼れば動きます

```html
<p id="msg">読み込み中…</p>
<script>
  async function main() {
    const msg = document.querySelector('#msg');
    try {
      const title = await makelet.kv.get('title', 'まだ題名がありません');
      msg.textContent = title;
    } catch (err) {
      msg.textContent = err.message;
    }
  }
  main();
</script>
```

### 一覧とページ送り

`list` が1回に読めるのは100件までです。続きがあるときは、返ってきた配列の `nextCursor` に文字が入っています。それを次の `list` の `cursor` に渡すと続きを読めます。続きが無いときは `nextCursor` が `null` です。

- 新しい順に読むときは `desc: true` を付けます
- 一定の間隔で読み直して最新を出すときは、間隔を5秒以上あけます（呼ぶたびに使える回数を使うため）

```html
<ul id="list"></ul>
<button id="more" hidden>もっと見る</button>
<script>
  const posts = makelet.db.collection('posts');
  let cursor = null;

  async function load() {
    const more = document.querySelector('#more');
    more.disabled = true;
    try {
      const page = await posts.list({ desc: true, limit: 20, cursor: cursor });
      for (const post of page) {
        const li = document.createElement('li');
        li.textContent = post.body;
        document.querySelector('#list').append(li);
      }
      cursor = page.nextCursor;
      more.hidden = cursor === null;
    } catch (err) {
      document.querySelector('#list').append(err.message);
    }
    more.disabled = false;
  }

  document.querySelector('#more').addEventListener('click', load);
  load();
</script>
```

### 閲覧者からの投稿

閲覧者が書くデータ（ひとこと・ランキング・予約など）は、kv ではなくコレクションに入れます。

- コレクションの権限は初め「見るだけ」で、そのままでは閲覧者は書けません。アプリの管理画面の「データ」で、そのコレクションの権限を「見る・足す」に変えます。変えたものが効くまで、10秒ほどかかります
- 権限が足りないと `data.permission_denied` のエラーになります。`err.code` で見分けて、作った人向けの案内を出せます
- 閲覧者が書いた文字を画面に出すときは、`innerHTML` ではなく `textContent` を使います（ほかの人のページで、勝手なプログラムが動かないようにするため）
- 書き込みは1アプリでおおよそ10秒に100回までです。送っている間はボタンを押せなくして、連打で何度も送らないようにします

```html
<form id="form">
  <input id="name" placeholder="なまえ" maxlength="20">
  <input id="body" placeholder="ひとこと" maxlength="200">
  <button id="send">送る</button>
</form>
<p id="msg"></p>
<ul id="list"></ul>
<script>
  const posts = makelet.db.collection('posts');

  async function showPosts() {
    const list = await posts.list({ desc: true, limit: 50 });
    const ul = document.querySelector('#list');
    ul.textContent = '';
    for (const post of list) {
      const li = document.createElement('li');
      li.textContent = (post.name || 'ななし') + '：' + post.body;
      ul.append(li);
    }
  }

  document.querySelector('#form').addEventListener('submit', async (e) => {
    e.preventDefault();
    const msg = document.querySelector('#msg');
    const send = document.querySelector('#send');
    send.disabled = true;
    msg.textContent = '保存中…';
    try {
      await posts.add({
        name: document.querySelector('#name').value,
        body: document.querySelector('#body').value,
      });
      msg.textContent = '送りました';
      await showPosts();
    } catch (err) {
      if (err.code === 'data.permission_denied') {
        msg.textContent = 'まだ書きこめません。作った人は、管理画面の「データ」で posts の権限を「見る・足す」にしてください。';
      } else {
        msg.textContent = err.message;
      }
    }
    send.disabled = false;
  });

  showPosts().catch((err) => {
    document.querySelector('#msg').textContent = err.message;
  });
</script>
```

### 画像のアップロードと path の保存

`files.upload` の結果には `url`（`https://アプリ名.makelet.app/_files/...`）と `path`（`/_files/...`）があります。データに保存するのは `path` にします。アプリの URL（名前）を変えると `url` は古くなりますが、`path` はそのまま使えるためです。

- `<img src="...">` には `path` をそのまま入れられます
- 閲覧者のページからアップロードするには、管理画面の「ファイル」で権限を「見る・上げる」に、画像の情報を入れるコレクションの権限も「見る・足す」にします
- 写真は送る前に、ブラウザの中で縮めて、撮った場所などの情報を消します

```html
<input type="file" id="photo" accept="image/*">
<p id="msg"></p>
<div id="gallery"></div>
<script>
  const photos = makelet.db.collection('photos');

  function addImage(path) {
    const img = document.createElement('img');
    img.src = path;
    img.alt = '';
    img.width = 160;
    document.querySelector('#gallery').append(img);
  }

  document.querySelector('#photo').addEventListener('change', async (e) => {
    const file = e.target.files[0];
    if (!file) return;
    const msg = document.querySelector('#msg');
    msg.textContent = 'アップロード中…';
    try {
      const result = await makelet.files.upload(file);
      await photos.add({ path: result.path });
      addImage(result.path);
      msg.textContent = 'アップロードしました';
    } catch (err) {
      msg.textContent = err.message;
    }
  });

  photos.list({ limit: 50 }).then((list) => {
    for (const photo of list) addImage(photo.path);
  }).catch((err) => {
    document.querySelector('#msg').textContent = err.message;
  });
</script>
```

### 外部サービスの呼び出し（makelet.fetch）

AI のサービスや天気のサービスなど、APIキーが要る外のサービスは `makelet.fetch` で呼びます。APIキーはコードに書きません。コードに書くと、アプリを見た人がだれでもキーを読めてしまい、作った人のお金で勝手に使われるためです。

- APIキーは、アプリの管理画面の「APIキー」で、名前（例：`OPENAI_KEY`）を付けて登録します。名前は英大文字・数字・`_` で書きます。登録するときに送り先（例：`api.openai.com`）も決めます。makelet はキーをその送り先にだけ送ります
- コードには名前だけを書きます。`makelet.fetch('OPENAI_KEY', { path: '/v1/chat/completions', method: 'POST', body: { ... } })`
- 送り先の URL を、ブラウザの `fetch` で直接呼ばないでください。キーが付かないので動きません
- 返ってくるのは、ブラウザの `fetch` と同じ普通の `Response` です。`res.ok` で成功したかを見て、`await res.json()` で中身を読みます
- 外のサービスのエラー（キーが違う、使いすぎなど）は `res.ok` が `false` の `Response` で返ります。`res.status` で番号を見ます
- makelet が送るのを断ったとき（APIキーが登録されていない `secrets.not_found`、1日の回数を使い切った `secrets.limit_reached` や `quota_exceeded` など）は、ほかの関数と同じく `MakeletError` を投げます。`try { ... } catch (err) { ... }` で受け取り、`err.message` を画面に出します
- 呼ぶたびに回数を使います。外のサービスの料金は作った人が払います。ボタンを押したときだけ呼び、送っている間はボタンを押せなくします
- 18歳以上の人のアカウントのアプリだけで使えます

```html
<textarea id="q" placeholder="しつもんを書いてね"></textarea>
<button id="ask">AI にきく</button>
<p id="answer"></p>
<script>
  document.querySelector('#ask').addEventListener('click', async () => {
    const ask = document.querySelector('#ask');
    const answer = document.querySelector('#answer');
    ask.disabled = true;
    answer.textContent = '考え中…';
    try {
      const res = await makelet.fetch('OPENAI_KEY', {
        path: '/v1/chat/completions',
        method: 'POST',
        body: {
          model: 'gpt-4o-mini', // 使うモデルの名前は、サービスの説明を見て決める
          messages: [{ role: 'user', content: document.querySelector('#q').value }],
        },
      });
      if (res.ok) {
        const data = await res.json();
        answer.textContent = data.choices[0].message.content;
      } else {
        // 外のサービスのエラー（キーが違う、使いすぎなど）
        answer.textContent = 'AI のサービスでエラーが起きました（' + res.status + '）';
      }
    } catch (err) {
      // makelet が断ったとき（APIキーが登録されていない、1日の回数を使い切ったなど）
      answer.textContent = err.message;
    }
    ask.disabled = false;
  });
</script>
```

### 閲覧者のログイン（makelet.auth）

アプリを見る人に Google でログインしてもらい、その人だけが書ける掲示板や、自分だけのメモを作れます。ログインした人を「会員」と呼びます。会員はアプリごとに別です。

- 会員ログインは、アプリを作った人が管理画面の「会員」のタブでオンにしたアプリでだけ使えます。18歳以上の人のアカウントのアプリだけで使えます
- `makelet.auth.enabled` が `true` のときだけ、ログインのボタンを出します。`false` のアプリで `makelet.auth.login()` を呼ぶと `member.not_enabled` のエラーになります
- ページを開くたびに `await makelet.auth.user()` で確かめます。ログインしていなければ `null`、していれば `{ id, name, registeredAt, labels }` です（`labels` は 1.3 から）。表示名（`name`）は `textContent` で出します（HTML として入れない）
- `makelet.auth.login()` を呼ぶと、画面がログインのページへ移ります。このあとに処理を書きません。終わるとアプリのページに戻ってきます
- `makelet.auth.logout()` は画面が移りません。終わったら画面を作り直します
- 「アカウント」のリンクを `/_makelet/member` に向けて置きます。会員はそこで、ログアウトしたり会員をやめたりできます
- 会員が足した記録には、足した会員の ID の `ownerId` が付きます。`post.ownerId === user.id` なら自分の記録です。自分の記録だけを読むときは `list({ mine: true })` にします
- コレクションの権限には、会員向けの3つがあります。`members_read`（権限の画面の名前は「会員だけ見る」。ログインした会員だけが見られる）・`member_own`（「誰でも見る／会員が足す・自分の記録を変える・消す」。誰でも見られて、会員が足せて、自分が足した記録だけを変えたり消したりできる）・`member_private`（「会員が自分の記録だけ見る・足す・変える・消す」。ほかの人の記録は見えない）。会員ログインを使うアプリは、どのコレクションを会員だけにするかを `data-permissions.json` に書きます（くわしくは「data-permissions.json」の節）
- 作者は会員に「ラベル」（例：有料会員）を付けられます。`user.labels` はその会員のラベルの名前の配列で、付いていなければ空の配列です（1.3 から）。`user.labels.includes('有料会員')` のように、画面の出し分けに使います
- ラベルの会員だけに見せる中身は、コードに書きません（コードに書いた中身は、だれでも読めてしまいます）。コレクションに置き、作者が管理画面でその中身を書きます。作者には、そのコレクションの権限を「ラベルの会員だけ見る」にするよう伝えます。この権限は `data-permissions.json` には書きません（作者が管理画面で選びます）
- ラベルの無い会員がそのコレクションを読むと `data.permission_denied` のエラーになり、`err.details.reason` が `'label_required'` になります。`catch` して、ラベルの会員だけが読めることを案内します
- 支払いなどと会員を結びつけられるように、会員の ID（`user.id`）をアプリの中で本人に見せます。支払いの確かめとラベルを付けることは、作者が自分で行います
- ログインしていない人が会員の要る読み書きをすると `member.login_required` のエラーになります。`err.code` で見分けて、ログインを勧めます
- パスワードやメールアドレスを、アプリで集めないでください。ログインは makelet と Google が行います

```html
<p id="who">読み込み中…</p>
<button id="login" hidden>ログイン</button>
<button id="logout" hidden>ログアウト</button>
<a id="account" href="/_makelet/member" hidden>アカウント</a>
<form id="form" hidden>
  <input id="body" placeholder="ひとこと">
  <button>送る</button>
</form>
<ul id="mine"></ul>
<p id="msg"></p>
<script>
  const posts = makelet.db.collection('posts');

  async function main() {
    const who = document.querySelector('#who');
    if (!makelet.auth.enabled) {
      who.textContent = 'このアプリにはログインの機能がありません';
      return;
    }
    try {
      const user = await makelet.auth.user();
      document.querySelector('#login').hidden = !!user;
      document.querySelector('#logout').hidden = !user;
      document.querySelector('#account').hidden = !user;
      document.querySelector('#form').hidden = !user;
      // 表示名は textContent で出す（HTML として入れない）
      who.textContent = user ? user.name + ' さん' : 'ログインすると書きこめます';
      const ul = document.querySelector('#mine');
      ul.textContent = '';
      if (!user) return;
      // 自分が書いた記録だけを読む
      const mine = await posts.list({ mine: true, desc: true });
      for (const post of mine) {
        const li = document.createElement('li');
        li.textContent = post.body;
        ul.append(li);
      }
    } catch (err) {
      who.textContent = err.message;
    }
  }

  document.querySelector('#login').addEventListener('click', () => {
    // 画面がログインのページへ移る。このあとに処理を書かない
    makelet.auth.login();
  });
  document.querySelector('#logout').addEventListener('click', async () => {
    try {
      await makelet.auth.logout();
      main();
    } catch (err) {
      document.querySelector('#msg').textContent = err.message;
    }
  });
  document.querySelector('#form').addEventListener('submit', async (e) => {
    e.preventDefault();
    const msg = document.querySelector('#msg');
    msg.textContent = '保存中…';
    try {
      await posts.add({ body: document.querySelector('#body').value });
      msg.textContent = '送りました';
      main();
    } catch (err) {
      if (err.code === 'member.login_required') {
        msg.textContent = 'ログインしてから書きこんでください';
        document.querySelector('#login').hidden = false;
      } else {
        msg.textContent = err.message;
      }
    }
  });
  main();
</script>
```

## エラー

関数が失敗すると `MakeletError` を投げます。`err instanceof makelet.MakeletError` で見分けられます。`message` は、そのまま閲覧者に見せてよい文です。

| 項目 | 型 | 意味 |
|---|---|---|
| `code` | 文字列 | エラーの種類（下の表の code）。'data.permission_denied' など |
| `message` | 文字列 | 理由を書いた平易な日本語。閲覧者にそのまま見せてよい |
| `status` | 数 か null | サーバーの返事の番号（HTTP のステータス）。SDK の中で見つけたエラーは null |
| `details` | なんでも | くわしい情報。無ければ null |
| `requestId` | 文字列 か null | 問い合わせのときに伝える番号 |

| code | status | いつ |
|---|---|---|
| `sdk.not_on_makelet` | — | makelet で公開したアプリのページの外（自分のパソコンで開いたファイル、AI のチャットの中の表示など）で呼んだ。プレビューで試してください |
| `sdk.network` | — | 通信できない、または時間内（15秒。アップロードは60秒、makelet.fetch は120秒）に返事が来ない |
| `sdk.invalid_argument` | — | 引数の形が違う（JSON にできない値、空の名前、makelet.fetch の名前や path の形、makelet.auth.login の provider など） |
| `sdk.not_available` | — | まだ使えない機能を呼んだ。onChange では、ブラウザが WebSocket を使えないとき（onError に届く） |
| `validation_failed` | 400 | 名前や値の形が決まりに合わない（キーが長すぎる、limit が範囲の外、11個以上のファイル、makelet.fetch の method や headers の形など） |
| `not_found` | 404 | 変えようとした記録や、消そうとしたファイルが無い |
| `payload_too_large` | 413 | 値や記録が100KB、画像が5MB、PDF が10MB、makelet.fetch で送る中身が1MB より大きい |
| `rate_limited` | 429 | 書き込みや makelet.fetch の呼び出しが多すぎる。SDK が1回だけ自動で待って送り直し、それでも混んでいるとき |
| `quota_exceeded` | 429 | データやファイルを保存できる量、月のアクセス数、または makelet.fetch のアカウント全体の1日の回数の上限に達した |
| `maintenance` | 503 | makelet が機能を一時的に止めている |
| `internal_error` | 500 | makelet の中で思わぬことが起きた |
| `data.permission_denied` | 403 | 権限で許されていない書き込みや削除をした。管理画面の「データ」「ファイル」で権限を変える。権限が「ラベルの会員だけ見る」のコレクションを、ラベルの無い会員が読んだときにも出て、`err.details.reason` が `'label_required'` になる（1.3 から）。権限が「足すだけ」のコレクションを読んだときにも出て、`err.details.reason` が `'add_only'` になる |
| `data.app_suspended` | 403 | アプリが運営に止められている |
| `data.class_only` | 403 | クラスの中だけで使えるアプリを、クラスの外から使おうとした |
| `data.app_ended` | 410 | アプリの公開が終わった |
| `data.preparing` | 503 | プレビュー・テスト公開のデータを準備している。SDK が1回だけ自動で待って送り直したあとも、まだ準備中のとき |
| `data.overloaded` | 503 | 混み合っている。SDK が1回だけ自動で待って送り直したあとも、まだ混んでいるとき |
| `files.unsupported_type` | 400 | 使えない形式のファイル（使えるのは JPEG・PNG・WebP・PDF）。SDK が送る前に見つけたときは status が null |
| `files.broken` | 400 | ファイルが壊れている |
| `files.dimensions_too_large` | 400 | 画像の縦や横が大きすぎる |
| `files.blocked` | 403 | アップロードできないファイル |
| `secrets.not_allowed` | 403 | このアプリでは makelet.fetch を使えない（アプリを作った人が18歳未満、生徒のアカウント、停止中など） |
| `secrets.check_blocked` | 403 | makelet が公開の前に自動でアプリを確かめている間に makelet.fetch を呼んだ（送らず、回数にも数えない） |
| `secrets.not_found` | 404 | その名前の APIキーが登録されていない。プレビューで作った人が開いたときは、管理画面の「APIキー」で登録する案内の文になる |
| `secrets.limit_reached` | 429 | その APIキーの1日の回数（作った人が決める）を使い切った。日本時間の0時に戻る |
| `secrets.upstream_failed` | 502 | 外のサービスにつながらなかった |
| `secrets.upstream_timeout` | 504 | 外のサービスが60秒たっても返事をしなかった |
| `member.login_required` | 401 | 会員の権限のコレクションを、ログインしていない人が読み書きした。`list({ mine: true })` をログインしていない人が呼んだ。`makelet.auth.login()` を勧める |
| `member.not_enabled` | 403 | 会員ログインがオフのアプリで `makelet.auth.login()` を呼んだ。SDK が通信の前に見つけるので status は null |
| `realtime.not_allowed` | — | 作者のプランでは onChange が使えない。つなぎ直さない |
| `realtime.unavailable` | — | makelet が onChange を一時的に止めている。つなぎ直さない。ページを開き直すと使えることがある |
| `realtime.too_many_connections` | — | このアプリにつながっている人が多すぎる。SDK が30秒待ってつなぎ直し、3回続けて断られたとき |

## 上限

| もの | 上限 | 超えたときの code |
|---|---|---|
| 値・記録1つの大きさ | 100KB まで | `payload_too_large` |
| kv のキー | 1〜128文字 | `validation_failed` |
| コレクションの名前 | 英数字・_・- の1〜64文字 | `validation_failed` |
| list で1回に読む数 | 1〜100件（何も指定しないと100件） | `validation_failed` |
| 書き込みの回数 | 1アプリでおおよそ10秒に100回まで | `rate_limited` |
| 1回の upload で送れる数 | 10個まで | `validation_failed` |
| 画像の大きさ | 縮めたあとで5MB まで | `payload_too_large` |
| PDF の大きさ | 10MB まで | `payload_too_large` |
| 画像の長い辺 | 2048px に縮める（resize: true のとき） | — |
| 返事を待つ時間 | 15秒（アップロードは60秒、makelet.fetch は120秒） | `sdk.network` |
| makelet.fetch で送る中身 | 1MB まで | `payload_too_large` |
| makelet.fetch の APIキーごとの1日の回数 | 作った人が決める | `secrets.limit_reached` |
| makelet.fetch の閲覧者1人あたりの回数 | APIキーごとに作った人が決める（初めは1分に10回） | `rate_limited` |
| makelet.fetch の閲覧者1人あたりの1日の回数 | アカウント全体の1日の回数の10分の1（最低10回） | `rate_limited` |
| makelet.fetch のアカウント全体の1日の回数 | プランによる | `quota_exceeded` |
| データ・ファイルの量、月のアクセス数 | プランによる | `quota_exceeded` |

## seed.json（最初に入れておくデータ）

アプリのいちばん上の場所に `seed.json` という名前のファイルを置くと、最初に入れておくデータになります。makelet は、プレビュー・テスト公開のデータを作るときと、はじめて本公開したとき（データが空のとき）に、この中身をアプリのデータに入れます。

- 中身は `kv` と `collections` の2つだけを持つ JSON のオブジェクトです。ほかの名前は使われません
- `kv`：キー（1〜128文字）と値（JSON にできる値）の組
- `collections`：コレクションの名前（英数字・_・- の1〜64文字）と、記録（オブジェクト）の配列の組
- 記録の中の `id`・`createdAt`・`updatedAt` は makelet が付けるので、入れても使われません
- アプリから `seed.json` を直接読むことはできません。閲覧者にも見えません。データは SDK の関数で読みます

- 値・記録1つは100KB まで
- 記録と kv の値は合わせて1,000件まで
- seed.json 全体で1MB まで

```json
{
  "kv": {
    "title": "クラスの掲示板",
    "best": 0
  },
  "collections": {
    "posts": [
      { "name": "せんせい", "body": "ここに、ひとことを書いてね" }
    ]
  }
}
```

## data-permissions.json（データの権限）

`data-permissions.json` は、会員ログイン（`makelet.auth`）を使うアプリだけが出すファイルです。見る人が書きこむコレクションそれぞれについて、会員だけが使うのか、だれでも使うのかを makelet に伝えます。会員ログインを使わないアプリは、出さなくてかまいません。出しても読まれません。

アプリのいちばん上の場所に `data-permissions.json` という名前で置きます。

- 中身は `version` と `collections` を持つ JSON のオブジェクトです。`version` はいまは `1` だけで、必ず書きます
- `collections`：コレクションの名前（英数字・_・- の1〜64文字）と権限の組。`kv` と `files` は書きません（書いても読まれません）
- 会員だけが使うコレクションは、会員向けの3つのどれかにします。`members_read`（権限の画面の名前は「会員だけ見る」。ログインした会員だけが見られる）・`member_own`（「誰でも見る／会員が足す・自分の記録を変える・消す」。誰でも見られて、会員が足せて、自分が足した記録だけを変えたり消したりできる）・`member_private`（「会員が自分の記録だけ見る・足す・変える・消す」。ほかの人の記録は見えない）
- だれでも使うコレクションは、`append`（「見る・足す」。見る人が足せる）か `read_write`（「見る・足す・変える・消す」。見る人が、ほかの人の記録も変えたり消したりできる）にします。`read_only`（「見るだけ」）も書けます。問い合わせ・申し込みのように、見る人が送るがほかの人には見せないコレクションは `add_only`（「足すだけ」）にします
- `folders`（1.4 から）：`files.upload(file, { folder: '名前' })` で名前を付けたフォルダに上げるファイルを、会員だけに見せるときに書きます。フォルダの名前（コレクションと同じ決まり）と、会員向けの3つのどれか（`members_read`・`member_own`・`member_private`）の組です。意味はコレクションの「足す」を「上げる」と読みかえます。フォルダは10個まで
- 見る人が書きこむコレクションを、1つも抜かさずに書きます。書かれていないコレクションは、会員だけかだれでもかが分かりません
- コードのコレクションの名前と、ここに書く名前を同じにします。コードを直したら、このファイルも直します
- 形が正しくないファイルは使われません
- このファイルを置いても、権限は自動では変わりません。作った人が makelet の画面で確かめて、変えたときだけ変わります
- アプリから `data-permissions.json` を直接読むことはできません。見る人にも見えません

- data-permissions.json 全体で64KB まで（超えると使われません）
- コレクションは100個まで（101個目からは使われません）
- フォルダは10個まで（11個目からは使われません）

```json
{
  "version": 1,
  "collections": {
    "notes": "member_private",
    "board": "append"
  }
}
```
