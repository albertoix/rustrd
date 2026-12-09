# rustrd
<p> <!-- <p align="center"> -->
<font size="4"><b>Remote Desktop Study</b></font>
</p>
    1. rust 언어로 리모트데스크탑을 만들어보기기 위한 프로젝트이다.

## Command History
```bash
@albertoix ➜ /workspaces/rustrd (main) $ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh   
@albertoix ➜ /workspaces/rustrd (main) $ source "$HOME/.cargo/env"   
@albertoix ➜ /workspaces/rustrd (main) $ which rustup   
@albertoix ➜ /workspaces/rustrd (main) $ which cargo   
@albertoix ➜ /workspaces/rustrd (main) $ rustup show   
@albertoix ➜ /workspaces/rustrd (main) $ ls -la .devcontainer <--- not   
ls: cannot access '.devcontainer': No such file or directory   
@albertoix ➜ /workspaces/rustrd (main) $ ls -l ~/.cargo/bin   
@albertoix ➜ /workspaces/rustrd (main) $ rustup default stable   
@albertoix ➜ /workspaces/rustrd (main) $ cargo new hello_rust   
@albertoix ➜ /workspaces/rustrd (main) $ cd hello_rust/   
@albertoix ➜ /workspaces/rustrd (main) $ cargo run   
   Compiling hello_rust v0.1.0 (/workspaces/rustrd/hello_rust)   
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.61s   
     Running `target/debug/hello_rust`   
Hello, world!   
```

## 목표

브라우저만으로
```bash
fn main() {
    println!("안녕하세요 Rust!");
}
```
를 실행해 보고,

이후 Windows 앱 개발의 기반이 되는 Rust 프로젝트를 생성해 보겠습니다.

## 1단계. GitHub 계정 준비

GitHub 계정이 없다면 가입합니다.

사이트:

https://github.com

가입 후 로그인합니다.

## 2단계. 새 저장소(Repository) 생성

오른쪽 상단

+
↓
New repository


선택

설정 예

Repository name : rust-test
Public
Add README 체크

생성

## 3단계. Codespaces 시작

저장소 화면에서

Code
 ↓
Codespaces
 ↓
Create codespace on main

클릭

약 1~2분 기다리면

VS Code 웹 버전이 열립니다.

화면은 대략:
```bash
Explorer
 ├─ README.md
 └─ Terminal
```
형태입니다.

## 4단계. 터미널 확인

하단에 터미널이 열려 있습니다.

명령 입력:

rustc --version

예

rustc 1.92.0

나오면 Rust가 이미 설치되어 있습니다.

다음 확인

cargo --version
## 5단계. 첫 프로젝트 생성

터미널:

cargo new hello_rust

결과:
```bash
hello_rust
 ├─ Cargo.toml
 └─ src
      └─ main.rs
```
폴더 생성

이동

cd hello_rust
## 6단계. 코드 수정

왼쪽 탐색기에서

src/main.rs

열기

기본:
```bash
fn main() {
    println!("Hello, world!");
}
```
변경
```bash
fn main() {
    println!("안녕하세요 Rust!");
}
```
## 7단계. 실행

터미널

cargo run

결과
```bash
Compiling hello_rust
Finished
Running
 
안녕하세요 Rust!
```
성공입니다.

## 8단계. Rust의 강점 체험

코드를 다음과 같이 바꿉니다.
```bash
fn main() {
    let x = 10;
    let y = 20;
 
    println!("합계={}", x + y);
}
```
실행

cargo run

결과

합계=30
## 9단계. Git 자동 저장

Codespaces의 장점입니다.

왼쪽 Source Control 클릭

변경 파일 확인

main.rs

메시지 입력

first rust test

Commit

Push

하면 GitHub에 저장됩니다.

다른 PC에서 접속해도 이어서 작업 가능합니다.

## 10단계. 제조 현장 활용 예제

사용자님은 제조AI와 스마트공장 분야에 관심이 있으므로 이런 코드가 재미있을 것입니다.
```bash
fn main() {
 
    let line_speed = 120;
    let defect = 5;
    let total = 1000;
 
    let rate =
        defect as f64 /
        total as f64
        * 100.0;
 
    println!("라인속도 : {}", line_speed);
    println!("불량률 : {:.2}%", rate);
 
}
```
실행

cargo run

결과

라인속도 : 120  
불량률 : 0.50%
## 11단계. AI 코딩 기능 활용

Codespaces 내부에서

Ctrl+Shift+P

또는

GitHub Copilot

사용 가능

예를 들어 주석 입력

// 생산량과 불량률을 계산하는 함수 작성

하면 AI가 코드를 제안합니다.

Rust 학습 속도가 매우 빨라집니다.

## 12단계. Windows 프로그램 개발 준비

다음 단계로는 GUI 프로그램을 만들어 봅니다.

Rust 생태계에서 가장 많이 사용하는 것은:
```bash
프레임워크	    특징
egui	       가장 배우기 쉬움
eframe	       egui 기반
Tauri	       상용 프로그램 수준
iced	       현대 UI
Dioxus	       React 스타일
```
# 입문 추천:

cargo add eframe
사용자님께 추천하는 학습 순서
## 1주차
Codespaces 사용
cargo
변수
함수
구조체
## 2주차
파일 읽기
CSV 처리
JSON 처리
## 3주차
PLC 데이터 구조
생산 데이터 수집 시뮬레이션
## 4주차
egui GUI 프로그램
2개월 후
Windows 실행파일(.exe) 생성
SQLite 연동
제조 설비 모니터링 프로그램

까지 충분히 가능합니다.


# rust 설치 고정 방법
## Codespaces에서 권장하는 방식

매번 설치하기 귀찮다면 프로젝트 루트에 .devcontainer/devcontainer.json을 만들어 Rust가 자동 설치되게 할 수 있습니다.

예:
```bash
{
  "image": "mcr.microsoft.com/devcontainers/rust:latest"
}
```
그 후:

Codespaces   
→ Rebuild Container

하면 새 Codespace가 생성될 때마다 Rust가 자동으로 준비됩니다.
방법 3: VS Code 데스크톱 사용 시

## VS Code 설치 후:

Ctrl+Shift+P

입력:

Codespaces: Connect to Codespace

선택하면 GitHub 계정에 연결된 Codespace 목록이 표시됩니다.

Codespace가 안 보이는 경우

확인할 사항:

저장소를 삭제했는가?

저장소를 삭제했다면 연결된 Codespace도 사용할 수 없습니다.

다른 GitHub 계정으로 로그인했는가?

현재 프롬프트에 보인:

@albertoix ➜ /workspaces/RustStart

으로 보아 albertoix 계정으로 생성한 Codespace 같습니다.

반드시 동일 계정으로 로그인해야 합니다.

Codespace가 만료되었는가?

무료 플랜에서는 장기간 사용하지 않으면 정지(stopped)되지만 보통 목록에는 남아 있습니다. 직접 삭제하지 않았다면 다시 시작할 수 있는 경우가 많습니다.
