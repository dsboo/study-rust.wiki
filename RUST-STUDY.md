### 러스트 컴파일
rustc main.rs

### Cargo
maven과 같은 역할

#### Cargo.toml
pom.xml과 같은 역할

#### 러스트 프로젝트 생성
cargo new hello_world --bin // 실행파일 생성의 경우 --bin을 붙임

#### 러스트 프로젝트 빌드
cargo build

#### 러스트 프로젝트 실행
cargo run



#### 러스트 프로젝트 배포
cargo build --release

### 러스트 라이브러리 모음

https://crates.io/ // https://mvnrepository.com와 같이 라이브러리명과 버전 dependency를 관리함

### 크레이트 crate
러스트에서 라이브러리를 패키징하는 단위, java의 jar와 같음

#### Cargo.lock

Cargo.toml의 dependency에 =0.3.0과 같이 명시하지 않으면 cargo는 시멘틱버저닝에 의해 0.3.X 버전대의 최신버전을 가져오면서
Cargo.lock에 해당 최신버전을 기록한다.그래서 다시 빌드를 할때 해당 버전보다 최신버전이 있다라도 Cargo.lock이 생성될 당시에 버전으로
컴파일하여 의존성이 깨질 가능성을 방지해준다.
만약 0.3.X 버전대의 최신버전을 사용하고 싶다면 cargo update로 Cargo.lock을 갱신한다.

Cargo.toml 버저닝 명시
정확히 0.3.0 버전만 사용하고 싶다면, =0.3.0을 사용할 수 있습니다. 만약 최신 버전을 사용하고 싶다면 *를 이용할 수 있고, 사용할 버전의 범위를 적을 수도 있습니다. 더 자세한 정보를 위해서는 Cargo 문서을 보시기 바랍니다.

### FFI(foreign function interface)

러스트 코드 안에서 C 코드를 매우 쉽게 호출할 수 있을 뿐 아니라, 결정적으로, 러스트 또한 C처럼 간단하게 호출될 수 있습니다.

### heap 메모리 할당

러스트에선 Box<T> 를 통해 힙에 메모리를 할당할수 있습니다.
러스트는 힙의 메모리가 사용이 끝나면 자동적으로 사라지나, drop으로 명시적으로 해제할 수 있다.

### 반복자 어댑터 (Iterator adapters)

함수형 프로그래밍의 map, filter

### 소비자(Consumers)

함수형 프로그래밍의 종단 연산 (etc, fold, foreach, collect, fold 등)

### 기본형

bool 1byte true false
char 4byte unicode(UTF-8) 1문자

#### 산술형 


    i8
    i16
    i32
    i64
    u8
    u16
    u32
    u64
    isize - 가변크기형, 머신의 bit수에 따라 달라짐, 64bit CPU / OS이면 8byte
    usize - 가변크기형, 머신의 bit수에 따라 달라짐, 64bit CPU / OS이면 8byte
    f32 4byte 부동소수점형
    f64 8byte 부동소수점형

#### 배열

let a = [1, 2, 3]; // a: [i32; 3]
let mut m = [1, 2, 3]; // m: [i32; 3]

#### 슬라이스

다른 데이터의 일부

let a = [0, 1, 2, 3, 4];
let middle = &a[1..4]; // A slice of a: just the elements 1, 2, and 3
let complete = &a[..]; // A slice containing all of the elements in a

#### str

str 타입은 가장 기본적인 문자열 타입입니다. unsized type

#### 튜플

튜플은 다음과 같이, 고정 크기의 순서가 있는 목록입니다:
let x: (i32, &str) = (1, "hello");

let mut x = (1, 2); // x: (i32, i32)
let y = (2, 3); // y: (i32, i32)

x = y;

let (x, y, z) = (1, 2, 3);

println!("x is {}", x);

##### 튜플 인덱싱

let tuple = (1, 2, 3);

let x = tuple.0;
let y = tuple.1;
let z = tuple.2;

println!("x is {}", x);

#### 함수

함수또한 타입으로 취급한다.
fn foo(x: i32) -> i32 { x }
let x: fn(i32) -> i32 = foo;

#### 테스트 코드 실행방법

cargo run --example [test name]

#### rust tags  파일 생성

https://github.com/dan-t/rusty-tags

단, vim  설정에서 ftplugin 설정이 잘 먹지 않는다면

vi ~/.vimrc

setlocal tags=./rusty-tags.vi;/,$RUST_SRC_PATH/rusty-tags.vi
autocmd BufWrite *.rs :silent exec "!rusty-tags vi --start-dir=" . expand('%:p:h') . "&"

위와 같이 한다. 플러그인 설정은 .vim 파일에 filetype plugin on 를 추가하면 된다고 나와있으나 잘 되지 않음..;;

#### 러스트 vim 설정 
https://github.com/ivanceras/rust-vim-setup

위 설정 시 단축키

````

CTRL-t  - Open/Close the files tab
CTRL-n  - Toggle relative / absolute numbering
CTRL-ww - Switch between the files tab and the main window
F2      - Focus cursor to files tab
<Enter> - open the focused files/directory, duh!
h,j,k,l - navigate the cursor left, down, up, right respectively
i       - insert mode, you can start typing in your code.
<ESC>   - back to default mode, where you can issue commands in vi
:w      - write/save the file, you are editing
:wqa    - save the file, then quit the editor closing vi including the files tab
````