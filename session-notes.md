# 学习会话 - 2025-12-17

**会话时长**：约 30 分钟  
**学习主题**：Runtime API - 类相关 API 和成员变量相关 API

---

## 学习内容

### 主题 1：Runtime API - 类相关 API

**学习内容**：
- `objc_allocateClassPair` - 动态创建一个类（参数：父类、类名、额外的内存空间）
- `objc_registerClassPair` - 注册一个类（要在类注册之前添加成员变量）
- `objc_disposeClassPair` - 销毁一个类
- `object_getClass` - 获取 isa 指向的 Class
- `object_setClass` - 设置 isa 指向的 Class
- `object_isClass` - 判断一个 OC 对象是否为 Class
- `class_isMetaClass` - 判断一个 Class 是否为元类
- `class_getSuperclass` - 获取父类

**理解程度**：
- 🟡 部分理解（基本掌握，但细节需要加深）

**关键概念**：
- `objc_allocateClassPair` 和 `objc_registerClassPair` 的区别：先分配再注册，注册后不能再添加成员变量
- `object_getClass` 和 `object_setClass` 直接操作对象的 isa 指针
- isa 指针指向类对象（Class），不是元类（MetaClass）

**代码示例**：
```objective-c
// 动态创建类
Class DynamicClass = objc_allocateClassPair([NSObject class], "DynamicClass", 0);
// 添加成员变量（必须在注册前）
class_addIvar(DynamicClass, "_name", sizeof(NSString*), log2(sizeof(NSString*)), "@");
// 注册类
objc_registerClassPair(DynamicClass);

// 获取和设置 isa
Class cls = object_getClass(obj);  // 获取 isa 指向的类
object_setClass(obj, [NewClass class]);  // 修改 isa 指针
```

**问题与困惑**：
- 已解决：理解了为什么已注册的类不能动态添加成员变量（类的结构体是只读的）

---

### 主题 2：Runtime API - 成员变量相关 API

**学习内容**：
- `class_getInstanceVariable` - 获取一个实例变量
- `class_copyIvarList` - 拷贝实例变量列表（最后需要调用 free 释放）
- `object_setIvar` / `object_getIvar` - 设置和获取成员变量的值
- `class_addIvar` - 动态添加成员变量（已经注册的类不能动态添加）
- `ivar_getName` / `ivar_getTypeEncoding` - 获取成员变量的相关信息

**理解程度**：
- 🟡 部分理解（基本掌握，但实际应用场景需要更多实践）

**关键概念**：
- `class_copyIvarList` 返回的数组是动态分配的内存，必须调用 `free()` 释放
- 函数名包含 `copy` 的 Runtime API 通常需要手动释放内存
- 已注册的类不能动态添加成员变量，因为类的结构体是只读的

**代码示例**：
```objective-c
// 获取所有成员变量
unsigned int count;
Ivar *ivars = class_copyIvarList([MyClass class], &count);
for (int i = 0; i < count; i++) {
    Ivar ivar = ivars[i];
    const char *name = ivar_getName(ivar);
    const char *type = ivar_getTypeEncoding(ivar);
    NSLog(@"成员变量: %s, 类型: %s", name, type);
}
free(ivars);  // 必须释放！

// 获取和设置成员变量值
Ivar ivar = class_getInstanceVariable([MyClass class], "_name");
id value = object_getIvar(obj, ivar);
object_setIvar(obj, ivar, newValue);
```

**问题与困惑**：
- 已解决：理解了为什么 `class_copyIvarList` 需要 free（动态分配的内存）

---

## 已掌握内容

✅ **本次会话中完全理解的内容**：
- `objc_allocateClassPair` 和 `objc_registerClassPair` 的区别和使用时机
- 为什么已注册的类不能动态添加成员变量（类的结构体是只读的）
- `class_copyIvarList` 需要调用 `free()` 释放内存的原因
- `object_getClass` 和 `object_setClass` 的基本作用（操作 isa 指针）
- KVO 使用动态创建类的场景

---

## 需要加强的内容

🟡 **本次会话中需要进一步学习的内容**：
- isa 指针指向类对象（Class）的准确理解（之前误以为是元类）
- Runtime API 的更多实际应用场景（目前只知道 KVO）
- 动态创建类的其他应用场景（JSON 解析、AOP 等）
- 成员变量 API 的实际应用（字典转模型等）

---

## 关键知识点总结

### 1. 类的动态创建流程
**解释**：先使用 `objc_allocateClassPair` 分配类，添加成员变量和方法，然后使用 `objc_registerClassPair` 注册，注册后不能再修改结构。  
**应用场景**：KVO、动态 JSON 解析、AOP  
**注意事项**：必须在注册前添加成员变量

### 2. isa 指针操作
**解释**：`object_getClass` 和 `object_setClass` 直接操作对象的 isa 指针，isa 指向类对象（Class），修改后对象的行为会按新类执行。  
**应用场景**：KVO 实现、运行时类型转换  
**注意事项**：修改 isa 会改变对象的所有行为

### 3. 内存管理规则
**解释**：Runtime API 中函数名包含 `copy` 的（如 `class_copyIvarList`）返回的是动态分配的内存，必须手动调用 `free()` 释放。  
**应用场景**：所有使用 `copy` 系列 API 的地方  
**注意事项**：忘记释放会造成内存泄漏

---

## 实际应用场景

### 1. KVO 实现
```objective-c
// KVO 内部会动态创建子类
Class kvoClass = objc_allocateClassPair([Person class], "NSKVONotifying_Person", 0);
// 重写 setter，添加通知逻辑
objc_registerClassPair(kvoClass);
object_setClass(person, kvoClass);  // 修改 isa
```

### 2. 字典转模型
```objective-c
// 获取所有成员变量，用于字典转模型
unsigned int count;
Ivar *ivars = class_copyIvarList([MyModel class], &count);
// 遍历设置值...
free(ivars);
```

---

## 问题与解答

### Q1: 为什么已注册的类不能动态添加成员变量？
**A**: 因为类的结构体（objc_class）是只读的，一旦类注册完成，内存布局就固定了，不能再修改。

### Q2: class_copyIvarList 为什么需要 free？
**A**: 因为 `class_copyIvarList` 内部使用 `malloc` 动态分配内存来存储成员变量列表，所以必须手动调用 `free()` 释放，否则会造成内存泄漏。

### Q3: isa 指针指向什么？
**A**: isa 指针指向类对象（Class），不是元类。修改 isa 后，对象的方法、属性查找都会按新类进行。

---

## 下次学习建议

### 优先复习
1. isa 指针的准确理解（类对象 vs 元类）
2. Runtime API 的内存管理规则（copy 系列需要 free）

### 下一步学习
1. Runtime API - 方法相关 API
2. Runtime API - 属性相关 API
3. 更多 Runtime API 的实际应用场景

### 实践建议
- 尝试写代码验证这些 API
- 实现一个简单的字典转模型功能
- 研究 KVO 的源码实现

---

## 学习感悟

今天学习了 Runtime API 中类和成员变量相关的 API，对动态创建类和操作 isa 指针有了基本理解。特别是理解了为什么已注册的类不能添加成员变量，以及 copy 系列 API 需要手动释放内存的规则。接下来需要更多实践来加深理解，特别是实际应用场景。

---

## 相关资源

- 视频：dayXX - Runtime API 类相关
- 课件：01-OC语法 - Runtime API 部分
- 源码：objc4 Runtime 源码

---

**学习状态**：🟡 学习中  
**信心水平**：3/5（基本理解，需要更多实践）

