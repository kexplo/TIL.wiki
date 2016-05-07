# TIL

페이지 따로 만들때까지 임시

# Windows 10에서 gVim 실행시 꺼지는 문제

정확한 원인은 `Python 2.7.11의 인스톨러` 문제였다.

위 문제와 YouCompleteMe가 합쳐지면서 생기는 복합적인 문제.

## 해결법

32bit용 python 사용 시

```cmd
reg copy HKLM\SOFTWARE\Python\PythonCore\2.7 HKLM\SOFTWARE\Python\PythonCore\2.7-32 /s /reg:32
```

64bit용 python 사용 시

```cmd
reg copy HKLM\SOFTWARE\Python\PythonCore\2.7 HKLM\SOFTWARE\Python\PythonCore\2.7-32 /s /reg:64
```

## 참고

* https://github.com/Valloric/YouCompleteMe/issues/2124
* https://github.com/vim/vim/issues/717
* https://github.com/vim/vim-win32-installer/blob/master/appveyor.bat#L89-L91
