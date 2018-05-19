# 1、单元测试和集成测试的区别：
* Web集成测试：在嵌入式的Servlet容器（Tomcat，Jetty）里启动应用程序，在真正的应用服务器里进行测试。
* Spring Mock MVC ：能在一个接近真实的模拟Servlet容器里启动应用程序，而不用实际启动应用服务器，相当于单元测试。
# 2、spring boot 测试
## 2.1引包

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>

```
## 2.2	Controller测试
实际开发中，我们一个工程会有很多的Controller、Service、DAO，但是我们每次测试可能就测一个接口。为了一个接口，要启动整个Tomcat，太浪费了。所以我们可以采用MockMVC，在不启动的服务的情况下进行测试制定的Controller。
### 具体的MockMVC步骤如下：
主要是使用如下两个注解：
@RunWith(SpringJUnit4ClassRunner.class)
@WebMvcTest()
* 注解说明：
  - @RunWith(SpringJUnit4ClassRunner.class)，这是JUnit的注解，告诉junit的框架应该是使用哪个testRunner。
  - SpringJUnit4ClassRunner：是一个JUnit类运行器，会为JUnit测试加载Spring应用程 序上下文，并为测试类自动织入所需的Bean。
  - @WebMvcTest，它会自动配置MockMvc，Mock MVC提供了一种强力的方式来测试MVC controllers，而不用启动一个完整的HTTP server。能够自动加载单元测试所需的配置信息。
### 具体实例如下：

* mockMvc.perform执行一个请求；
* MockMvcRequestBuilders.get("")构造一个请求(还可以通过链式调用添加cookie，param,
* cotent,contentType等信息
* ResultActions.andExpect添加执行完成后的断言
* resultActions.andReturn().getResponse().setCharacterEncoding("UTF-8") 执行完之后返回的结果进行UTF-8编码。
* ResultActions.andDo添加一个结果处理器，表示要对结果做点什么事情，比如此处使用MockMvcResultHandlers.print()输出整个响应结果信息。

### 主要涉及的类：
  -  //即用来Mock客户端请求需要的所有数据
  -  MockMvcRequestBuilders
  -  //Mock测试用到的所有相关方法
  -  MockMvc
  -  //处理返回结果
  -  MockMvcResultHandlers


**待测试的类中使用如下快捷键就会生成相应的测试类选择模板。**
 -  Ctrl+Shift +T
## 2.3、Service测试
* 在实际开发中，Service的逻辑处理比较多，应该是最先被测试的
 -  @RunWith(SpringJUnit4ClassRunner.class)
 -  @SpringBootTest(classes = WebApplication.class)
 -  @SpringBootTest注解可以加载配置文件，其中WebApplication是spring-boot的启动类。

由于一个项目中我们会写很多很多测试类，而测试类上面是需要以下几个注解的，每建一个类都去补注解，太麻烦，我们就在这个类中加上注解，其他测试类直接继承这个类就好了。
如：

```
/**
 * Created by jihaifeng on 2018/5/17.
 */
@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = WebApplication.class)
public class BaseTest {

}

```

例子：

```

/**
 * Created by jihaifeng on 2018/5/14.
 */

public class JobApiTest extends BaseTest {
    @Autowired
    private JobApi jobApi;
    @Test
    public void testCreateOrUpdateJob() {
        UserJobVO userJobVO = new UserJobVO();
        userJobVO.setCity(101010100);
        userJobVO.setLowSalary(10);
        userJobVO.setLowSalary(20);
        userJobVO.setBrandName("滴滴出行");
        userJobVO.setPositionName("java架构师");
        userJobVO.setUserId(1021);
        userJobVO.setBossJobId(1);
        userJobVO.setDescription("很好的职业值得拥有");
        jobApi.createOrUpdateJob(userJobVO);
    }

```

## 2.4、Mock假数据
Mock的Service或者DAO实例时候，必须通过如下注解注入实例：
@MockBean
private JobApi jobApi;

当某个dubbo服务没有数据返回时候，或本地Service或者DAO没有写完时候，可以Mock假数据使接口返回Mock的数据，从而使得程序能够顺利测试。
栗子：

```
@Test
public void mockResponse() throws Exception{
    when(jobApi.handleShareJobCallback(1025,1905,74,0)).thenReturn(ResultWrapper.success("This IS OK HAHA"));
    ResultActions resultActions = mockMvc.perform(post(baseUrl + "/shareCallback.json")
            .header("mt", ticket)
            .param("shareId","1905")
            .param("jobId", EncryptUtils.rc4EncryptId(74))
            .contentType(MediaType.APPLICATION_FORM_URLENCODED));
    resultActions.andReturn().getResponse().setCharacterEncoding("UTF-8");
    resultActions.andExpect(status().isOk()).andDo(print());
}
```

返回结果如下：
 
注意事项：
若使用@Autowire注解注入会报如下错误：

 

Mockito用于测试时进行打桩处理；通过它可以指定某个类的某个方法在什么情况下返回什么样的值。 
Mockito常用测试场景描述如下： 
- 指定打桩对象的返回值 
- 判断某个打桩对象的某个方法被调用及调用的次数 
- 指定打桩对象抛出某个特定异常
Mockito的使用，一般有以下几种组合： 
- do/when：包括doThrow(…).when(…)/doReturn(…).when(…)/doAnswer(…).when(…) 
- given/will：包括given(…).willReturn(…)/given(…).willAnswer(…) 
- when/then: 包括when(…).thenReturn(…)/when(…).thenAnswer(…) 

