```go

		expectedErrorMessage := utils.Response{
			RecodeRows: 1,
			Result: []interface{}{
				utils.CreateErrorMessage("age", "年齢は必須又は整数値のみです。"),
				utils.CreateErrorMessage("industry", "業種は必須です。"),
				utils.CreateErrorMessage("total_amount", "総支給額は必須です。"),
				utils.CreateErrorMessage("deduction_amount", "差引額は必須です。"),
				utils.CreateErrorMessage("take_home_amount", "手取額は必須です。"),
				utils.CreateErrorMessage("classification", "分類は必須です。"),
				utils.CreateErrorMessage("user_id", "ユーザーIDは必須です。"),
				utils.CreateErrorMessage("payment_date", "報酬日付は必須です。"),
			},
		}
```