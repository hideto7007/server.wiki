以下のような処理があるとして`utils.NewToken`をmock化したい場合このままではmock化することは不可能である
理由としては、インターフェイスが独立してるためテストコードでmockを渡してもその結果が反映されない

```go
func (af *apiSingDataFetcher) PostSingInApi(c *gin.Context) {


	dbFetcher, _, _ := models.NewSingDataFetcher(config.DataSourceName)
	result, err := dbFetcher.GetSingIn(requestData.Data[0])
	if err != nil || len(result) == 0 {
		response := utils.Response[requestSingInData]{
			ErrorMsg: "サインインに失敗しました。",
		}
		c.JSON(http.StatusUnauthorized, response)
		return
	}

	token, err := utils.NewToken(userId, 12) // ここをmock化したい!!

	token, err := af.TokenFetcher.NewToken(userId, 12)
	if err != nil {
		response := utils.Response[requestSingInData]{
			ErrorMsg: "トークンの生成に失敗しました。",
		}
		c.JSON(http.StatusInternalServerError, response)
		return
	}

}
```

その場合の解決として、mockgenライブラリを使ってモック化したい対象ソースコードからモック生成することができる

具体的な使い方

まず、モック対象処理で構造体のインターフェイス定義する
これを行わないとモック生成した際に何も生成されなくなる
```go
// TokenFetcher インターフェースの定義
type TokenFetcher interface {
	GenerateJWT(UserId int, ExpirationDate int) (string, error)
	NewToken(UserId int, ExpirationDate int) (string, error)
	RefreshToken(UserId int, ExpirationDate int) (string, error)
}

// 依存先でポインターを呼び出せるようにするための定義
type TokenDataFetcher struct{}

// 依存先呼び出し関数
// 最初に定義したインターフェイスがポインターで呼び出すことができる
func NewTokenFetcher() TokenFetcher {
	return &TokenDataFetcher{}
}


// トークン生成関数
func (tg *TokenDataFetcher) GenerateJWT(UserId int, ExpirationDate int) (string, error) {
	// トークンの有効期限を設定
処理省く
}

// 新規有効期限付きのトークン発行
func (tg *TokenDataFetcher) NewToken(UserId int, ExpirationDate int) (string, error) {
　　　　　// ポインターを使って関数呼び出し
	return tg.GenerateJWT(UserId, ExpirationDate)
}


```

モック生成コマンド
- sourceはモック生成元
- destinationはモック生成後

```bash
go install github.com/golang/mock/mockgen@latest
```
```bash
export PATH=$PATH:$(go env GOPATH)/bin
```
```bash
mockgen -source=./utils/utils.go -destination=./mock/utils/utils_mock.go
```

モック生成結果がこちら
```go
type MockTokenFetcher struct {
	ctrl     *gomock.Controller
	recorder *MockTokenFetcherMockRecorder
}

// MockTokenFetcherMockRecorder is the mock recorder for MockTokenFetcher.
type MockTokenFetcherMockRecorder struct {
	mock *MockTokenFetcher
}

// NewMockTokenFetcher creates a new mock instance.
// モック定義する際に最初に呼び出す!!!!
func NewMockTokenFetcher(ctrl *gomock.Controller) *MockTokenFetcher {
	mock := &MockTokenFetcher{ctrl: ctrl}
	mock.recorder = &MockTokenFetcherMockRecorder{mock}
	return mock
}

// EXPECT returns an object that allows the caller to indicate expected use.
func (m *MockTokenFetcher) EXPECT() *MockTokenFetcherMockRecorder {
	return m.recorder
}

// GenerateJWT mocks base method.
func (m *MockTokenFetcher) GenerateJWT(UserId, ExpirationDate int) (string, error) {
	m.ctrl.T.Helper()
	ret := m.ctrl.Call(m, "GenerateJWT", UserId, ExpirationDate)
	ret0, _ := ret[0].(string)
	ret1, _ := ret[1].(error)
	return ret0, ret1
}
```



そしたら、テストコードで生成モックのパッケージを呼び出して実際にモック化する

```go
		// gomock のコントローラを作成
		ctrl := gomock.NewController(t)
		defer ctrl.Finish()

		// TokenFetcher のモックを作成
		mockTokenFetcher := mock_utils.NewMockTokenFetcher(ctrl)

		// モックの挙動を定義 ここが実際にモック化されてる箇所
		mockTokenFetcher.EXPECT().
			NewToken(gomock.Any(), gomock.Any()).
			Return("", fmt.Errorf("トークン生成エラー"))

		w := httptest.NewRecorder()
		c, _ := gin.CreateTestContext(w)

		body, _ := json.Marshal(data)
		c.Request = httptest.NewRequest("POST", "/api/singin", bytes.NewBuffer(body))
		c.Request.Header.Set("Content-Type", "application/json")

		// GetSingIn のモック化
		patches1 := ApplyMethod(
			reflect.TypeOf(&models.SingDataFetcher{}),
			"GetSingIn",
			func(_ *models.SingDataFetcher, data models.RequestSingInData) ([]models.SingInData, error) {
				return resMock, nil
			})
		defer patches1.Reset()

		// モックを使って API を呼び出し
		fetcher := apiSingDataFetcher{
			TokenFetcher:  mockTokenFetcher,　モック化された結果
			CommonFetcher: common.NewCommonFetcher(),
		}
		fetcher.PostSingInApi(c)
```

これでモック化完了！！