Welcome to the tanomimaster-openapi wiki!

# サンプルコード

REST APIを利用する際に簡易的にリクエスト内容やレスポンス内容を確認する際に利用できるコマンドを掲載しておきます。
コードはCSH系で書かれているので、BSH系をお使いの方は環境変数の定義などを置き換えてご利用ください。

## 小売向け


```fish
set host https://development.tanomimaster.com
set retail_token REPLACE_WITH_YOUR_TOKEN

curl -s -H "Authorization: Token $retail_token" "$host/api/v1/retail/shipping_addresses" | jq
curl -s -H "Authorization: Token $retail_token" "$host/api/v1/retail/shipping_addresses?retail_sales_office_code=c5775db149a374ceb3425b092c" | jq
curl -s -H "Authorization: Token $retail_token" "$host/api/v1/retail/shipping_addresses?retail_branch_code=4ca1222662167daede088b9d05" | jq

curl -s -H "Authorization: Token $retail_token" "$host/api/v1/retail/shipping_addresses/253c8717952e678106298b6625" | jq

curl -s -H "Authorization: Token $retail_token" "$host/api/v1/master/retails" | jq
curl -s -H "Authorization: Token $retail_token" "$host/api/v1/master/retails/3ridxeh4s1" | jq


curl -s -H "Authorization: Token $retail_token" "$host/api/v1/master/retails/3ridxeh4s1/retail_branches" | jq
curl -s -H "Authorization: Token $retail_token" "$host/api/v1/master/retails/3ridxeh4s1/retail_branches/88709143c4f7623eb24ff94451" | jq


curl -s -H "Authorization: Token $retail_token" "$host/api/v1/master/retails/3ridxeh4s1/retail_branches/88709143c4f7623eb24ff94451/retail_sales_offices" | jq
curl -s -H "Authorization: Token $retail_token" "$host/api/v1/master/retails/3ridxeh4s1/retail_branches/88709143c4f7623eb24ff94451/retail_sales_offices/3d8836493014050fe80e8e963f" | jq



curl -s -H "Authorization: Token $retail_token" "$host/api/v1/retail/retail_users" | jq


```




## メーカー向け


```fish

set host "https://development.tanomimaster.com"
set maker_token "FaJGUUbpde4DSuGZUM6VUB4dnboW+0o0XJpyj1g0zNr2w5+8UQghR99Isjzg2Z89"


curl -s -H "Authorization: Token $maker_token" "$host/api/v1/master/makers" | jq
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/master/makers/anedd1bup5" | jq
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/master/makers/anedd1bup5/maker_branches" | jq
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/master/makers/anedd1bup5/maker_branches/c6ef06fc9a7efd6045cf9e05c4" | jq
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/master/makers/anedd1bup5/maker_branches/c6ef06fc9a7efd6045cf9e05c4/maker_sales_offices" | jq
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/master/makers/anedd1bup5/maker_branches/c6ef06fc9a7efd6045cf9e05c4/maker_sales_offices/b69980937ff8da735504c690bc" | jq


# 黒伝連携前キャンセルを取得
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers?is_confirmed=false&is_cancel_confirmed=false" | jq

# 黒伝連携前キャンセル連携済みを取得
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers?is_confirmed=false&is_cancel_confirmed=true" | jq

# 黒伝連携済み注文取得
curl -s -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers?is_confirmed=true&status=0" | jq

# 受注を確定
curl -s -X POST -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers/Z2lkOi8vdGFub21pbWFzdGVyLXd3dy9PcmRlcnNNYWtlci8zNQ/order_products/1/confirm" | jq

# キャンセルを確定
curl -s -X POST -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers/Z2lkOi8vdGFub21pbWFzdGVyLXd3dy9PcmRlcnNNYWtlci8zNQ/order_products/1/cancel" | jq



curl -s -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers?is_cancel_confirmed=false" | jq

# ページ送り
for x in (seq 10)
  echo "page $x"
  curl -s  -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers?status=4&limit=100&page=$x" | jq '.items[].code'
end

# 1ぺーいに表示する項目を100件
curl -s  -H "Authorization: Token $maker_token" "$host/api/v1/maker/orders_makers?status=4&limit=100&delivery_date_from=2023-04-11&delivery_date_to=2023-04-11" | jq

```

