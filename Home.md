이 패키지의 사용법을 설명하는 Wiki입니다.
=================================

#### 해당 코드를 이용해 goBithumb를 import 후 사용할 수 있습니다.

```go
import (
    b "github.com/lutergs/gobithumb"
)

func main(){
    BithumbClient := b.NewBithumb("Connect Key값", "Secret Key값")
)
```

#### 이후, 예제와 같은 방식으로 사용하시면 됩니다.

```go
    ticker, reqTime, err := BithumbClient.GetTicker(b.BTC, b.KRW)
    if err != nil{
        panic(err)
    }
```

### 1. 패키지 내에서 오류를 막기 위해, 패키지 내에 지정된 상수와 자료형을 입출력으로 사용합니다. 
#### 상수에 대한 설명으로 [여기](https://github.com/LuterGS/goBithumb/wiki/1.-상수) 를 참고해주세요.
### 2. Public API 사용법은 [여기](https://github.com/LuterGS/goBithumb/wiki/2.-Public-API-사용하기) 를 참고해주세요.
### 3. Private API 사용법은 [여기](https://github.com/LuterGS/goBithumb/wiki/3.-Private-API-사용하기) 를 참고해주세요.





