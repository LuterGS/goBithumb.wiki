Public API
==================================

## 프로젝트의 Public API 함수를 설명합니다.
### type에 대한 설명은 [상수](https://github.com/LuterGS/goBithumb/wiki/상수) 를 참고해주세요.
***
## 목차
### [1. GetTradableCoinList](#1-gettradablecoinlist) - 빗썸의 현재 거래되는 코인 리스트 구하기
### [2. GetTicker](#2-getticker) - 빗썸의 현재 코인에 대한 정보 구하기
### [3. GetOrderbook](#3-getorderbook) - 빗썸의 현재 코인에 대한 주문 정보 구하기
### [4. GetTransactionHistory](#4-gettransactionhistory) - 빗썸의 현재 코인에 대한 체결완료 리스트 구하기
### [5. GetAssetsStatus](#5-getassetsstatus) - 빗썸의 현재 코인에 대한 입출금 가능 정보 구하기
### [6. GetBTCI](#6-getbtci) - 빗썸 지수 정보 구하기
### [7. GetCandleStick](#7-getcandlestick) - 코인의 봉 데이터 구하기
***
***



## 1. GetTradableCoinList
### 빗썸의 현재 거래되는 코인 리스트 구하기
#### 예시
```go
import(
	b "github.com/lutergs/gobithumb"
)
...
    coinList := BithumbClient.GetTradableCoinList()
...
```
#### Ticker를 이용해, 현재 Ticker가 조회되는 모든 코인 리스트를 구합니다.
#### 입력 파라미터
* 없음
#### 출력 파라미터
* __[]Currency__ : 거래되는 코인의 슬라이스
***

## 2. GetTicker
### 빗썸의 현재 코인에 대한 정보 구하기
#### 예시
```go
    ticker, reqTime, err := BithumbClient.GetTicker(b.BTC, b.KRW)
```
#### 빗썸의 [Ticker API](https://apidocs.bithumb.com/docs/ticker) 를 이용해, Ticker를 가져옵니다.
#### 입력 파라미터
* __orderCurrency__ (type __Currency__): 조회할 코인
* __paymentCurrency__ (type __Currency__): 결제할 통화 (BTC, KRW만 사용 가능)
#### 출력 파라미터
* __map[Currency]Ticker__: 조회의 결과
    * 정상적으로 처리되었다면, ticker[b.BTC] 와 같은 방식으로 Ticker 자료형에 접근할 수 있다.
    * Ticker는 구조체이며, 내부에 [Ticker API](https://apidocs.bithumb.com/docs/ticker) 에서 정의된, 각 코인에 대한 해당 값들이 있다.
        * __OpeningPrice__ (type __float64__): 00시 기준으로의 시가를 의미한다.
        * __ClosingPrice__ (type __float64__): 00시 기준으로의 종가를 의미한다.
        * __MinPrice__ (type __float64__): 00시 기준으로의 저가를 의미한다.
        * __MaxPrice__ (type __float64__): 00시 기준으로의 고가를 의미한다.
        * __UnitsTraded__ (type __float64__): 00시 기준으로의 총 거래량을 의미한다.
        * __AccTradeValue__ (type __float64__): 00시 기준으로의 총 거래금액을 의미한다.
        * __PrevClosingPrice__ (type __float64__): 전일 종가를 의미한다.
        * __UnitsTraded24H__ (type __float64__): 최근 24시간의 거래량을 의미한다.
        * __AccTradeValue24H__ (type __float64__): 최근 24시간의 총 거래금액을 의미한다.
        * __Fluctate24H__ (type __float64__): 최근 24시간의 변동가를 의미한다.
        * __FluctateRate24H__ (type __float64__): 최근 24시간의 변동률을 의미한다.
* __time.Time__: 조회한 시간
* __error__: [Bithumb API](https://apidocs.bithumb.com/docs/err_code) 의 에러코드
***

## 3. GetOrderbook
### 빗썸의 현재 코인에 대한 주문 정보 구하기
#### 예시
```go
    orderbook, reqTime, err := BithumbClient.GetOrderbook(b.BTC, b.KRW)
```
#### 빗썸의 [Orderbook API](https://apidocs.bithumb.com/docs/order_book) 를 이용해, Orderbook을 가져옵니다.
#### 입력 파라미터
* __orderCurrency__ (type __Currency__): 조회할 코인
* __paymentCurrency__ (type __Currency__): 결제할 통화 (BTC, KRW만 사용 가능)
#### 출력 파라미터
* __map[Currency]Orderbook__: 조회의 결과
    * 정상적으로 처리되었다면, orderbook[b.BTC] 와 같은 방식으로 Ticker 자료형에 접근할 수 있다.
    * Orderbook은 구조체이며, 내부에 [Orderbook API](https://apidocs.bithumb.com/docs/order_book) 에서 정의된, 각 코인에 대한 해당 값들이 있다.
        * __Bids__, __Asks__ (type __[]Bidask__): 각각 매수, 매도 주문 리스트를 의미한다.
    * Bidask는 구조체이며, 다음의 값이 들어있다.
        * __Price__ (type __float64__): 주문이 제시한 코인 값
        * __Quantity__ (type __float64__): 해당 가격에 제시되어있는 코인의 값
    * 즉, __orderbook[b.BTC].Bids[0].Price__ 와 같이 접근 가능하다.
* __time.Time__: 조회한 시간
* __error__: [Bithumb API](https://apidocs.bithumb.com/docs/err_code) 의 에러코드
***

## 4. GetTransactionHistory
### 빗썸의 현재 코인에 대한 체결완료 리스트 구하기
#### 예시
```go
    trHistory, reqTime, err := BithumbClient.GetTransactionHistory(b.BTC, b.KRW)
```
#### 빗썸의 [Transaction History API](https://apidocs.bithumb.com/docs/transaction_history) 를 이용해, Transaction History를 가져옵니다.
#### 입력 파라미터
* __orderCurrency__ (type __Currency__): 조회할 코인
* __paymentCurrency__ (type __Currency__): 결제할 통화 (BTC, KRW만 사용 가능)
#### 출력 파라미터
* __[]OneTransaction__: 조회의 결과
    * 정상적으로 처리되었다면, trHistory[0] 과 같은 방식으로 OneTransaction 자료형에 접근할 수 있다.
    * OneTransaction은 구조체이며, 내부에 [Transaction History API](https://apidocs.bithumb.com/docs/transaction_history) 에서 정의된, 각 코인에 대한 해당 값들이 있다.
        * __TransactionDate__ (type __time.Time__): 거래가 성립된 시간
        * __Type__ (type __string__): 거래의 종류를 의미한다. ("bid" : 매수, "ask" : 매도)
        * __UnitsTraded__ (type __float64__): 해당 거래의 거래량을 의미한다.
        * __Price__ (type __float64__): 해당 거래의 거래가격을 의미한다.
        * __Total__ (type __float64__): 해당 거래의 거래 금액을 의미한다.
    * 즉, __trHistory[0].Total__ 과 같이 접근 가능하다.
* __error__: [Bithumb API](https://apidocs.bithumb.com/docs/err_code) 의 에러코드
***

## 5. GetAssetsStatus
### 빗썸의 현재 코인에 대한 입출금 가능 정보 구하기
#### 예시
```go
    isDepositable, isWithdrawalable, err := BithumbClient.GetAssetsStatus(b.BTC)
```
#### 빗썸의 [Assets Status API](https://apidocs.bithumb.com/docs/assets_status) 를 이용해, 코인의 거래가능 정보를 가져옵니다.
#### 입력 파라미터
* __orderCurrency__ (type __Currency__): 조회할 코인
#### 출력 파라미터
* __bool__ : 해당 코인으로의 입금이 가능한지를 의미한다.
* __bool__ : 해당 코인에서의 출금이 가능한지를 의미한다.  
* __error__: [Bithumb API](https://apidocs.bithumb.com/docs/err_code) 의 에러코드
***

## 6. GetBTCI
### 빗썸 지수 정보 구하기
#### 예시
```go
    btci, reqTime, err := BithumbClient.GetBTCI()
```
#### 빗썸의 [BTCI API](https://apidocs.bithumb.com/docs/btci) 를 이용해, 빗썸 지수를 가져옵니다.
#### 입력 파라미터
* 없음
#### 출력 파라미터
* __BTCI__ : 조회의 결과
  * 정상적으로 처리되었다면, BTCI 내부의 자료형으로 정보에 접근 가능하다.
  * BTCI는 구조체이며, 내부에 해당 값을 가지고 있다.
    * __BTAI__, __BTMI__ (type __BT_I__): 각각 BTAI, BTMI 지수를 의미한다.
  * BT_I는 구조체이며, 내부에 해당 값을 가지고 있다.
    * __MarketIndex__ (type __float64__): 시장 기준 지수를 의미한다.
    * __Rate__ (type __float64__: 등락률을 의미한다.
    * __Width__ (type __float64__): 등락폭을 의미한다.
* __time.Time__ : 조회한 시간
* __error__: [Bithumb API](https://apidocs.bithumb.com/docs/err_code) 의 에러코드
***

## 7. GetCandleStick
### 코인의 봉 데이터 구하기
#### 예시
```go
    candleStick, err := BithumbClient.GetCandleStick(b.BTC, b.KRW, b.Min1)
```
#### 빗썸의 [CandleStick API](https://apidocs.bithumb.com/docs/candlestick) 를 이용해, 봉 데이터를 가져옵니다.
#### 입력 파라미터
* __orderCurrency__ (type __Currency__): 조회할 코인
* __paymentCurrency__ (type __Currency__): 결제할 통화 (BTC, KRW만 사용 가능)
* __chartInterval__ (type __TimeInterval): 봉의 시간 간격
#### 출력 파라미터
* __[]OneCandleStick__: 조회의 결과
    * 정상적으로 처리되었다면, candleStick[0] 과 같은 방식으로 OneCandleStick 자료형에 접근할 수 있다.
    * OneCandleStick은 구조체이며, 내부에 [CandleStick API](https://apidocs.bithumb.com/docs/candlestick) 에서 정의된, 각 코인에 대한 해당 값들이 있다.
        * __Time__ (type __time.Time__): 봉의 시간을 의미한다.
        * __OpeningPrice__ (type __float64__): 봉 기준으로의 시가를 의미힌다.
        * __ClosingPrice__ (type __float64__): 봉 기준으로의 종가를 의미힌다.
        * __HighPrice__ (type __float64__): 봉 기준으로의 고가를 의미힌다.
        * __LowPrice__ (type __float64__): 봉 기준으로의 저가를 의미힌다.
        * __UnitsTraded__ (type __float64__): 봉 기준으로의 거래량을 의미힌다.
    * 즉, candleStick[0].OpeningPrice 와 같이 접근 간으하다.
* __error__: [Bithumb API](https://apidocs.bithumb.com/docs/err_code) 의 에러코드
***





