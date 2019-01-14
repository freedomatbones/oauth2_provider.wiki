* OAuth2.0: 特定のデータへ特定の操作を許可 する仕組み  
  認証（Authentication）の仕組みではなく  
  認可（Authorization）の仕組み。access_tokenを返してくれる  
  認証(IDPWでログインとか)は仕様にないから各々でやる

* OpenID Connect: OAuth 2.0 ＋ Identity Layer  
  OAuth 2.0で標準化されていないが、ID連携に必要な機能を標準化  
  UserInfo Endpoint(ユーザーの情報取るAPI)が仕様化した  
  access_tokenに加えてid_tokenを返してくれるようになった  

---

Authorization Code FlowとImplicit Flow
があるが、
SPAやiOS/Androidの場合はImplicit Flow

Token置換攻撃が危険なので、
id_token(JWT)の検証が必須らしい。

providerはid_tokenの公開鍵を返す
endpointを持つため、id_tokenの検証は
可能

---

Q.　id_tokenを検証しても、access_tokenが正しいとは限らないんじゃないか説
A.　https://openid-foundation-japan.github.io/openid-connect-implicit-1_0.ja.html#ImplicitFlow
```
2.2.  ID Token
  ...
  at_hash
REQUIRED. Access Token のハッシュ値. Implicit Flow 内で ID Token が access_token とともに発行された場合 (この項で説明しているOpenID Connectのサブセットではこのケースに該当する), この Claim は必須である (REQUIRED). この値は, access_token の ASCII バイト列のハッシュ値の左半分を Basd64URL エンコードしたものであり, ハッシュアルゴリズムは ID Token の JOSE Header にある alg Header Parameter で用いられるハッシュアルゴリズムと同じものを用いる. 例えば alg が RS256 であれば, access_token の SHA-256 ハッシュ値を計算し, その左半分の128ビットを Base64URL エンコードする. at_hash は大文字小文字を区別する文字列である.
```

リソース(Backend)はfontendからaccess tokenを受け取って、
userinfo endpointを叩いてuserを取得すれば良いのかな。

nuxt の auth-moduleでログインするとid_tokenが捨てられるから検証しようがないような
