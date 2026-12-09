# Ichibiyori バックエンド機能仕様

この資料は、[概要書](./01_Overview.md)に示す機能範囲のうち、現行バックエンドのAPI、認証条件、主要な入力制約をまとめたものです。テーブル構造は[DB仕様書](./02_DBSpec.md)、テスト観点は[バックエンドテスト仕様書](./03_BackTestSpec.md)を参照してください。

## システム構成と共通仕様

- ASP.NET Core 8 Web API、Entity Framework Core、PostgreSQLで構成する
- 認証にはHttpOnly Cookieを使用し、APIはJSONまたは画像・フォームデータを扱う
- 認証チケットの有効期間は14日で、スライド更新する。「ログイン状態を保持する」を選択した場合は14日間の永続Cookieを発行し、本番環境ではSecure属性を有効にする
- 未認証時は401、権限不足時は403を返し、ログイン画面へのHTTPリダイレクトは行わない
- 認証エンドポイントは接続元IPごとに1分あたり10回、潮汐API呼び出しは1分あたり20回に制限する
- APIの入力検証に失敗した場合は400、対象がない・閲覧不可の場合は404を返す。重複登録などの競合は必要に応じて409を返す

## API仕様

### 認証・アカウント

| メソッド・パス | 認証 | 機能・主な条件 |
| --- | --- | --- |
| `POST /api/auth/register` | 不要 | multipartで表示名、メール、パスワード、任意のプロフィール画像を登録し、自動ログインする。表示名1〜24文字、メール254文字以内、パスワード8〜128文字。重複メールは409。画像はJPEG・PNG・WebP、4MB以下 |
| `POST /api/auth/login` | 不要 | メールとパスワードで認証する。`rememberMe`に応じてCookieの永続期間を設定する。認証失敗は401 |
| `GET /api/auth/me` | ログイン | ログイン中の本人情報を返す |
| `GET /api/auth/Users` | 管理者 | ユーザー一覧を返す |
| `PUT /api/auth/me/profile` | ログイン | 表示名とプロフィール画像を更新する。画像の削除も指定できる |
| `GET /api/auth/me/profile-image` | ログイン | 本人のプロフィール画像を返す |
| `DELETE /api/auth/me` | ログイン | 現在のパスワードを再確認し、本人のアカウントと関連データを削除してログアウトする |
| `POST /api/auth/logout` | ログイン | 認証Cookieを破棄する |

### 釣果

| メソッド・パス | 認証 | 機能・主な条件 |
| --- | --- | --- |
| `GET /api/catches` | 不要 | 新しい釣果順にページ取得する。`page`は1以上、`pageSize`は最大100。非公開投稿は本人にだけ返し、他者の「地域のみ公開」投稿では詳細地点と座標を隠す |
| `GET /api/catches/following` | ログイン | フォロー中ユーザーの公開・地域公開投稿を新しい順に返す。地域公開では詳細地点と座標を隠す |
| `GET /api/catches/map` | 不要 | 座標が設定された「詳細を公開」投稿だけを地図用データとして返す |
| `GET /api/catches/count` | 不要 | 非公開以外の釣果件数を返す |
| `GET /api/catches/saved` | ログイン | 保存した釣果を保存日時の新しい順に返す |
| `POST/DELETE /api/catches/{id}/saved` | ログイン | 釣果を保存／保存解除する |
| `POST/DELETE /api/catches/{id}/hidden` | ログイン | 釣果を自分の表示対象から非表示／再表示する |
| `POST /api/catches/{id}/reports` | ログイン | 釣果を通報する。理由は「不適切な内容」「スパム」「誤情報」「その他」。自分の投稿は通報できず、同じ投稿への重複通報は409 |
| `GET /api/catches/reports` | 管理者 | 通報一覧を返す。`status`で`Pending`、`Resolved`、`Dismissed`を絞り込める |
| `PUT /api/catches/reports/{id}/status` | 管理者 | 通報状態を更新する |
| `POST /api/catches` | ログイン | multipartで釣果を新規登録する。投稿者はログインユーザーに設定する |
| `PUT /api/catches/{id}` | 投稿者本人 | 釣果を更新する。他者の投稿は403 |
| `DELETE /api/catches/{id}` | 投稿者本人 | 釣果を削除する。他者の投稿は403 |
| `GET /api/catches/photos/{id}` | 不要 | 写真を返す。非公開投稿の写真は投稿者本人以外には返さない |
| `GET /api/catches/{id}/comments` | 不要 | 閲覧可能な釣果のコメントを古い順に返す |
| `POST /api/catches/{id}/comments` | ログイン | コメントを投稿する。本文は1〜1000文字 |
| `POST/DELETE /api/catches/{id}/like` | ログイン | いいねを追加／解除し、いいね数と本人の状態を返す |

釣果の登録・更新では、魚種（1〜32文字）、地域（1〜60文字）、場所（1〜60文字）、釣り方（1〜32文字）、仕掛け（1〜48文字）、公開範囲が必要です。サイズは0〜999cm、重さは0〜99,999g、コメントは240文字以内です。公開範囲は`private`（非公開）、`region`（地域のみ公開）、`public`（詳細を公開）から指定します。

写真はJPEG・PNG・WebPに限り、1枚4MB以下、1投稿最大3枚です。リクエスト全体は13MB以下で、画像の形式はファイル内容から検証します。APIは写真なしの登録も受け付けますが、フロントエンドの投稿フォームでは1枚以上を必須にしています。緯度・経度は両方未指定、または緯度-90〜90・経度-180〜180の範囲で指定します。API側では釣れた日時が未来かどうかは検証しません。

### ユーザー・フォロー

| メソッド・パス | 認証 | 機能・主な条件 |
| --- | --- | --- |
| `GET /api/users/{userId}` | 不要 | 公開プロフィール、フォロー数、フォロー状態、公開・地域公開の釣果（最大30件）を返す |
| `GET /api/users/{userId}/profile-image` | 不要 | 公開プロフィール画像を返す |
| `GET /api/users/me/following` | ログイン | フォロー中のユーザー一覧を返す |
| `GET /api/users/{userId}/follow` | 不要 | フォロー数とログイン中ユーザーのフォロー状態を返す |
| `POST/DELETE /api/users/{userId}/follow` | ログイン | フォロー／解除する。自分自身へのフォローは不可 |

### 釣行メモ・潮汐・通知

| メソッド・パス | 認証 | 機能・主な条件 |
| --- | --- | --- |
| `GET /api/fishing-trips?year={year}&month={month}` | ログイン | 指定月の本人の釣行メモを日付順に返す |
| `PUT /api/fishing-trips` | ログイン | 日付ごとの釣行メモを新規保存または更新する。本文は1〜2000文字 |
| `DELETE /api/fishing-trips/{yyyy-MM-dd}` | ログイン | 指定日の本人の釣行メモを削除する |
| `GET /api/locations/prefectures` | 不要 | 潮汐地点が登録された都道府県一覧を返す |
| `GET /api/locations/search?query={query}` | 不要 | 都道府県名・エリア名で潮汐地点を検索する。最大50件 |
| `GET /api/locations/{id}/tide` | 不要 | 登録地点の座標を使って潮汐APIからデータを取得する |
| `GET /api/notifications/comments` | ログイン | 自分の釣果についた未読コメント通知と未読件数を返す。通知一覧は最大50件 |
| `POST /api/notifications/comments/read` | ログイン | 通知カーソルを更新して既読にする。未来時刻や負の通知IDは不可 |

## 公開範囲と権限

- `private`の釣果・写真・コメントは投稿者本人だけが閲覧できる
- `region`の釣果は地域情報を公開するが、詳細な場所と座標は他ユーザーに返さない
- `public`の釣果は詳細な場所を公開し、座標がある場合は地図にも掲載する
- 投稿の更新・削除は投稿者本人に限定する。管理者であっても他人の投稿を編集・削除するAPIは設けていない
- 通報一覧の閲覧と状態変更、ユーザー一覧の取得はAdministratorロールに限定する
