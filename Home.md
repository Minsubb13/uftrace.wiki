# 1. VSCode 원격 디버깅 환경 구축

## 1-1. 원격 디버깅에 필요한 VSCode Extension 설치하기

### 1-1-1. Remote Development Extension 설치

1. 화면 왼쪽에서 `Exensions` (윈도우 기준 단축키는 Ctrl+Shift+X) 클릭
2. `remote development` 입력 후 엔터
3. 검색 결과 중 `Remote Development`의 `Install` 버튼 클릭

![1](https://github.com/user-attachments/assets/b497f2b3-8702-4cd8-94e0-167b5bd79904)

### 1-1-2. C/C++ Extension Pack 설치

1. 화면 왼쪽에서 `Exensions` (윈도우 기준 단축키는 Ctrl+Shift+X) 클릭
2. `c/c++` 입력 후 엔터
3. 검색 결과 중 `C/C++ Extension Pack` 의 `Install` 버튼 클릭

![2](https://github.com/user-attachments/assets/9faa6ccc-6687-48fc-b3fd-957f3c13f888)

## 1-2. VSCode로 원격 리눅스 환경에 접속

- 원격 리눅스 환경에 접속하기 위한 SSH 설정하기
    - `Ctrl+Shift+P` 키를 눌러 창을 하나 띄우고, `ssh`를 입력해 검색해 `Remote-SSH: Add New SSH Host…`를 선택한다.
        
        ![3](https://github.com/user-attachments/assets/68056546-a5ae-42ae-8f07-d21686dd0659)

        
    - 아래와 같이 `[계정명]@[원격 리눅스 IP]` 형식으로 입력한 뒤 엔터
        
        ![4](https://github.com/user-attachments/assets/1a9409a6-ebf3-489d-a8b2-7c9202fa330c)

        
    - 해당 부분에서는 어떤 항목을 눌러도 상관없으며, 여기서는 상단에 있는 항목을 선택한다.
        
        ![5](https://github.com/user-attachments/assets/3624c18e-2517-474c-bb11-bdcff2be9699)

        
- 원격 리눅스 환경에 저장된 코드를 로컬 VSCode에서 보기
    - `Ctrl+Shift+P` 키를 눌러 창을 하나 띄우고, `ssh`를 입력해 검색해 `Remote-SSH: Connect Current Window to Host…`를 선택한다.
        
        ![6](https://github.com/user-attachments/assets/250c4c54-01ee-4e42-a993-0f3ddb6be189)

    - 위에서 추가했던 원격 리눅스 환경의 IP를 선택한다.

        ![7](https://github.com/user-attachments/assets/742e8a0b-70c3-447f-8ec9-9db9ed46d352)
        
    - 원격 리눅스 환경의 계정 비밀번호를 입력한다. (비밀번호를 입력하는 과정은 여러번 반복될 수 있음)
        
        ![8](https://github.com/user-attachments/assets/99de9b75-0ad4-4e06-b926-a546eacc2134)


# 2. 원격 gdb로 uftrace를 디버깅 하기 위한 lauhch.json 생성

## 2-1. lauhch.json 생성하는 방법

![9](https://github.com/user-attachments/assets/e123dcac-0ed4-4fbd-a80f-ad24fd971cd1)

## 2-2. launch.json에 아래 내용 추가

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [{
        "name" : "uftrace debugging",
        "type" : "cppdbg",
        "request" : "launch",
        "program" : "${workspaceRoot}/uftrace",
        "args" : [],
        "stopAtEntry" : true,
        "cwd" : "${workspaceFolder}",
        "environment": [],
        "externalConsole": false,
        "MIMode": "gdb",
        "miDebuggerPath": "/usr/bin/gdb",
        "setupCommands": [{
            "description": "gdb pretty print",
            "text" : "-enable-pretty-printing",
            "ignoreFailures": true
        }]
    }]
}
```

## 2-3. launch.json의 몇몇 인자 소개

- **“args”**
    - `"args"` 는 프로그램 실행 시 입력하는 인자를 넣기 위해 사용하는 옵션으로, 인자를 여러개 입력할 수 있도록 리스트 형식으로 구성되어 있다.
    - 해당 옵션은 `uftrace` 실행 시 입력할 수 있는 Command 목록인 `record, live, …` 등을 입력하는데 사용할 수 있다.
    
- **“stopAtEntry”**
    - `“stopAtEntry”`는 브레이크 포인트를 걸지 않고 시작해도 무조건 프로그램의 시작 위치인 메인 함수에 멈추도록 하는 옵션으로, 브레이크 포인트 없이 시작할 때 유용하게 사용할 수 있다.

# 3. 디버깅 시작하기

## 3-1. 브레이크 포인트 없이 uftrace 디버깅 시작해보기

- `“stopAtEntry”`를 `true`로 설정하고 키보드의 `F5` 를 눌러 디버깅을 시작하면 아래 화면과 같이 `uftrace`의 `main()` 함수 첫 부분에서 멈추는 것을 확인할 수 있다.
    
    ![10](https://github.com/user-attachments/assets/0ff8113c-8a7c-4c56-a9e3-beec04469567)

- 화면 상단의 디버깅을 위한 버튼을 눌러도 되고, 아래의 단축키를 사용해 디버깅을 진행할 수 있다.
    - **Continue (F5) :** 브레이크 포인트를 만날 때 까지 프로그램 실행
    - **Step Over (F10) :** 함수를 만나면 함수로 들어가지 않고 한 줄씩 따라가기
    - **Step Into (F11) :** 함수를 만나면 함수로 들어가 한 줄씩 따라가기
    - **Step Out (Shift + F11) :** 현재 함수를 빠져나가기
    - **Restart (Ctrl + Shift + F5) :** 디버깅하고 있는 프로그램을 재실행
    - **Stop (Shift + F5) :** 디버깅하고 있는 프로그램 종료

- 아래와 그림과 같이 변수 명 위에 마우스 커서를 올리거나 VSCode 화면의 왼쪽에 있는 `VARIABLES`에서 현재 변수에 들어가 있는 값을 확인할 수 있다.
    
    ![11](https://github.com/user-attachments/assets/28c0918d-76d5-4c40-a303-bdcc69d95cb4)

- 현재는 디버깅을 실행해도 `uftrace`의 command에 해당하는 인자를 주지 않은 상태이기 때문에 몇 줄 따라가다 보면 프로그램이 바로 종료된다.

## 3-2. uftrace의 특정 command 디버깅 해보기

### 3-2-1. uftrace로 추적에 사용할 타겟 프로그램 빌드하기

- 터미널 창에서 `uftrace`의 소스 코드가 위치한 곳으로 이동 후 아래 명령을 실행한다.
    
    ```bash
    $ gcc -pg -g -o t-abc tests/s-abc.c
    
    $ ls -l t-abc
    -rwxrwxr-x 1 gichoel gichoel 18160  8월  6 02:57 t-abc
    ```
    
    - `-pg` 옵션은 `uftrace`의 `mcount()`를 사용한 추적 기능을 활용하기 위함이고, `-g` 옵션은 우리가 사용할 디버거가 디버깅 정보를 활용하기 위함이다.

### 3-2-2. uftrace로 타겟 프로그램을 추적하기 위해 launch.json 수정하기

- 여기서는 `uftrace`의 여러 명령 중 `live` 명령을 사용해 타겟 프로그램을 추적하는 과정을 디버깅 할 예정이다.
- 위에서 빌드한 타겟 프로그램의 경우 `t-abc`라는 실행 파일 명으로 빌드하였고, 이를 `uftrace`의 `live` 명령으로 추적하기 위해 실행하는 명령어는 아래와 같다.
    
    ```bash
    $ uftrace live t-abc
    ```
    

- 위 명령에서 `live t-abc` 부분을 `“args”` 에 넣으면 되고, 전체 `launch.json`의 내용은 아래와 같다.
    - 만약, `record` 명령을 사용해 추적을 진행하고 한다면 `“live”`를 `“record”`로 변경하면 된다.
    
    ```json
    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [{
            "name" : "uftrace debugging",
            "type" : "cppdbg",
            "request" : "launch",
            "program" : "${workspaceRoot}/uftrace",
            **"args" : ["live", "t-abc"],**
            "stopAtEntry" : true,
            "cwd" : "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
            "setupCommands": [{
                "description": "gdb pretty print",
                "text" : "-enable-pretty-printing",
                "ignoreFailures": true
            }]
        }]
    }
    ```
    

### 3-2-3. uftrace 디버깅 실행해보기

- 위에서 설정한 `launch.json`에 의해 이번에는 한 줄씩 따라가다 보면 이번에는 `cmds/live.c` 파일의 `command_live()` 함수로 따라가는 것을 확인할 수 있다.
- 한 줄씩 쭉 따라가다 보면 몇 줄 안따라갔는데 생각보다 일찍 `uftrace`가 종료되는 것을 확인할 수 있고, 이는 정상적인 현상이며 아래에서 별도로 설명하도록 한다.

    ![12](https://github.com/user-attachments/assets/5dbd2986-fde2-40b6-855e-16910d6e0b8d)

### 3-2-4. 왜 uftrace가 생각보다 일찍 끝나죠?

- fork() 함수의 동작 원리
    - **TODO:** fork() 함수의 동작 원리 작성하기
    
- 위에서 디버깅을 해보면 uftrace의 코드 규모보다 너무 일찍 끝나는 것을 확인할 수 있고, 그에 대한 이유는 아래와 같다.
- 중간에 따라가며 확인했을 수 있겠지만, `uftrace`는 내부적으로 `fork()` 함수를 실행해 자식 프로세스를 실행하는 것을 확인할 수 있고 **gdb는 별도의 설정이 없는 경우 fork()로 생성한 자식 프로세스의 코드를 따라가지 않는다**.
- gdb가 `fork()`로 생성한 자식 프로세스의 코드를 따라가도록 하려면 `set follow-fork-mode child` 라는 별도의 설정이 필요하며, `VSCode`에서는 아래와 같이 `launch.json`의 `setupCommand`에 항목을 추가해 해당 옵션을 설정해 줄 수 있다.
    
    ```json
    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [{
            "name" : "uftrace debugging",
            "type" : "cppdbg",
            "request" : "launch",
            "program" : "${workspaceRoot}/uftrace",
            "args" : ["record", "t-abc"],
            "stopAtEntry" : true,
            "cwd" : "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
            "setupCommands": [{
                "description": "gdb pretty print",
                "text" : "-enable-pretty-printing",
                "ignoreFailures": true
            },
            **{   "description": "The new process is debugged after a fork. The parent process runs unimpeded.",
                "text": "-gdb-set follow-fork-mode child",
                "ignoreFailures": true
            }**]
        }]
    }
    ```
    

### 3-2-5. mcount_init() 함수부터 디버깅해서 따라가보기

- `libmcount`의 시작 지점이 되는 `mcount_init()` 함수부터 따라가기 위해서 `mcount_init()` 내부의 `mcount_startup()` 함수에 브레이크 포인트를 설정한다.

    ![13](https://github.com/user-attachments/assets/7762800c-bea7-4da1-b11b-5c02586ba952)

- 이후, `F5`키를 눌러 디버거를 시작하고 따라가면 아래와 같이 설정한 브레이크 포인트에 걸리는 것을 확인할 수 있다.
    
    ![14](https://github.com/user-attachments/assets/56c9d2c8-7c9e-43eb-9e69-d90d06010609)

- 이후 작업은 원하는 대로 `libmcount` 코드를 따라가 보며 디버깅을 수행할 수 있다.

# 4. 부록

## 4-1. libmcount 디렉토리의 코드 수정 후 브레이크 포인트가 정상 동작하지 않는 경우

- libmcount 디렉토리 내부의 소스코드를 수정 후 디버거가 브레이크 포인트가 아닌 다른 위치에서 멈추는 경우 아래 해결책을 사용하면 된다.
- 해당 이슈는 `make install` 명령을 사용하여 이미 시스템에 uftrace를 설치한 경우 발생하며, 디버거가 실행하며 참조하는 소스 코드는 수정한 최신 버전이나 `libmcount.so` 파일을 이미 시스템에 설치된 파일을 바라보기 때문에 그런 현상이다.

- 아래와 같이 `args`에 `"--libmcount-path=."` 을 추가해준다.
    
    ```json
    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [{
            "name" : "uftrace debugging",
            "type" : "cppdbg",
            "request" : "launch",
            "program" : "${workspaceRoot}/uftrace",
            **"args" : ["live", "--libmcount-path=.", "t-abc"],**
            "stopAtEntry" : true,
            "cwd" : "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
            "setupCommands": [{
                "description": "gdb pretty print",
                "text" : "-enable-pretty-printing",
                "ignoreFailures": true
            }]
        }]
    }
    ```