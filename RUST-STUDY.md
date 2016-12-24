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
