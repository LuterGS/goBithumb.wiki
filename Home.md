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
...
    ticker, reqTime, err := BithumbClient.GetTicker(b.BTC, b.KRW)
    if err != nil{
        panic(err)
    }
```




