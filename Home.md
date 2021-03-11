## 문제

```go
for {
  var inputNum int
  
  fmt.Printf("Number of array: ")
	_, err := fmt.Scanln(&inputNum)
	if err != nil {
    fmt.Println("input error")
    continue
	}
  fmt.Println(inputNum)
}
```

위와 같이 숫자 입력에 대한 에러처리를 해줬다.



```
Number of array: A
input error!

Number of array:
```

이런 결과를 예상했지만

```
Number of array: A
input error
Number of array: input error

Number of array:
```

```
Number of array: yun
input error
Number of array: input error
Number of array: input error
Number of array: input error

Number of array:
```

이런 식으로 이미 입력에 대한 에러가 발생했지만 계속해서 입력을 받고 에러가 반복되었다. 이는 입력 버퍼에 fmt.Scanln 코드만으로는 다 입력받지 못한 데이터가 남아있어서 발생하는 문제로 stdin을 flush 시켜서 해결할 수 있는 것으로 보인다.



```go
if err != nil {
	var flushStdin string
	fmt.Scanln(&flushStdin)
  // ...
}
```

위와 같이 남아있는 데이터를 읽어내는 방식으로 해결이 되는 것 같았다.

하지만...

```go
inputArr := make([]int,inputNum)

for i := range inputArr {
   _, err := fmt.Scan(&inputArr[i])
   if err != nil {
      var flushStdin string
      fmt.Scanln(&flushStdin)
      return inputArr, true
   }
}
```

배열 입력 시에는 위와 같이 숫자 하나를 입력받을 때와는 달리 한 라인에 여러 개의 숫자를 입력받기 때문에 Scanln 대신 Scan으로 입력을 받았다. 실행 결과는 다음과 같았다.

```
Number of array: 1 2
input error
Number of array:
```

```
Number of array: 1
Input: 1 2
[1]

Number of array: Input: 
```

입력값에 대한 에러처리가 잘 되지만 array input의 개수가 array number보다 많이 들어오는 것은 잡아내지 못하는 문제가 발생했다.

<br/>

## 해결

```go
package main

import (
	"fmt"
	"bufio"
	"os"
)

func main() {
	for {
		inputArr, isError := scanInput()
		if isError == true {
			fmt.Println("input error!")
			continue
		}
		fmt.Println(inputArr)
	}
}

func scanInput() ([]int, bool) {
	stdin := bufio.NewReader(os.Stdin)
	var inputNum int
	var inputArr []int

	fmt.Printf("\nNumber of array: ")
	_, err := fmt.Fscanln(stdin, &inputNum)
	if err != nil {
		stdin.Discard(stdin.Buffered())
		return inputArr, true
	}

	fmt.Printf("Input: ")
	inputArr = make([]int,inputNum)
	for i := range inputArr {
		_, err := fmt.Fscanln(stdin, &inputArr[i])
		if err != nil {
			stdin.Discard(stdin.Buffered())
			return inputArr, true
		}
	}

	if stdin.Buffered() != 0 {
		return inputArr, true
	}

	return inputArr, false
}
```

buffered i/o 관련 기능을 제공하는 bufio package의 buffered(), discard() 함수를 사용해서 해결했다.

buffered() 함수는 현재 버퍼에서 더 읽을 수 있는 바이트의 수를 반환해주기 때문에 입력 개수를 초과하는 경우를 파악할 수 있었고 discard() 함수는 현재 버퍼에서 input 값만큼의 바이트를 skip해주기 때문에 buffered()함수와 함께 사용해 버퍼에 남은 데이터를 입력받지 않고 넘길 수 있었다.