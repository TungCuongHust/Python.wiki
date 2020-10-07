- native coroutine, async/await xuất hiện từ phiên bản python3.5
### Generators 
- Generators là một function dùng để tạo ra các dữ liệu. Việc tạo ra dữ liệu trả về bằng từ khóa **yield**. Một generator có thể có nhiều **yield**
- Chức năng của yield và return khá giống nhau, chỉ khác là 1 function chỉ có 1 **return** còn một function thì có thể có nhiều **yield**
- Function thì trả về về dữ liệu và kết thúc, và nếu ta gọi lại hàm thì sẽ thực thi lại từ đầu. Nhưng **generator** thì có thể **yield** một giá trị và dừng tại **yield** thứ nhất đó. Sau đó nếu gọi lại hàm generator thì sẽ nhận 1 giá trị khác ở yield tiếp theo nếu có.

Ví dụ:
```
def simple_gen():
    yield "Hello"
    yield "World"
gen = simple_gen()
print(gen)
print("First: ", next(gen))
print("Second: ", next(gen))
```
Kết quả:
```
<generator object simple_gen at 0x7fea65327ac0>
First: Hello
Second: World
```
- Một generator function không trả về giá trị mà chỉ trả về một generator object. Vì vậy ta dùng **next()** bên trong là generator để lặp qua các giá trị.
- Ngoài ra ta còn có thể dùng for để lặp qua các giá trị:

Ví dụ:
```
def simple_gen():
    yield "Hello"
    yield "World"
gen = simple_gen()
for x in gen:
    print(x)
```

Kết quả:
```
Hello
World
```

**Tổng kết**: Một generator là một hàm có thể tạm dừng việc thực thi hàm (bằng từ khóa yield)và tạo ra nhiều gía trị thay vì chỉ tạo ra một gía trị. Một generator object giống với interable.
### Coroutines