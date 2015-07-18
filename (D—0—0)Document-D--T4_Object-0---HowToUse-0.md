### HowToUse
    将工程T4_SuperClass中的T4_SuperClass文件夹拷贝至自建工程，
    并在[工程名]-prefix.pch引入头文件 #import "T4_SuperClass.h" 
    (ps. 文档描述中以大写字母开关为类对象，小写字母开头为实例对象)
### Class Name:
    T4_Object
### Description:
    封装系统的NSObject, 添加常用方法，工程中使用NSObject的场景均应替换成T4_Object
### Usage:
    @interface MyObject:T4_Object
### Methods:
#### + (T4_Object *)shareInstance (D-0-0-M-0)
#### Description:
    构造方法，创建子类对象的单例，并返回父类指针，可强制转换为子类指针
#### Usage:
    MyObject *myObject = (MyObject *)[MyObject shareInstance];
#### + (T4_Object *)instanceFromDic:(NSDictionary *)dic (D-0-0-M-2)
#### Description:
    构造方法，由字典创建子类对象实例，并返回父类指针，可强制转换为子类指针
#### Usage:
    NSDictionary *propertyDic = @{@"uID":@"H6012", @"name":@"Mitty"};
    MyObject *myObject = (MyObject *)[MyObject instanceFromDic: propertyDic];
#### - (NSDictionary *)dictionary (D-0-0-M-3)
#### Description:
    获取当前实例的字典表达形式
#### Usage:
    NSDictionary *propertyDic = [myObject dictionary];
#### + (T4_Object *)loadUserDefault (D-0-0-M-4)
#### Description:
    提供快捷持久化存储方案，每个类只允许一条本类实例记录，本方法为读取
#### Usage:
    MyObject *myObject = (MyObject *)[MyObject loadUserDefault];
#### + (void)saveUserDefault:(T4_Object *)myObject (D-0-0-M-5)
#### Description:
    提供快捷持久化存储方案，每个类只允许一条本类实例记录，本方法为写入
#### Usage:
    [MyObject saveUserDefault:myObject];
#### - (T4_Object *)clear (D-0-0-M-6)
#### Description:
    清除当前实例所有属性的赋值，基本类型置0，对象指针置nil
#### Usage:
    [myObject clear]; 