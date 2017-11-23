## **Some notes about unit test**

* Unit testing for Android can be classified into:

1. Local unit tests - tests which can run on the JVM.
2. Instrumented unit tests - tests which require the Android system.

## Local unit test
1-You do not need to learn any framework to start Unit testing, there are many testing frameworks out there, like Mockito or PowerMock or Robolectric, each framework is available to solve a problem that will exist if the code is not designed to be testable .

2-TDD (Test Driven Development) is a way of Development where we write the test code first, then we write the code that passes these tests ... this skill is a different skill than Unit testing.

3-A Unit test is a "method" that tests the behavior of another method with certain input, so we can have multiple Unit tests for a single method, each Unit test is testing the result of the target method after giving it a certain input.

# JUnit framework has set of basic assets:

* void assertEquals(expected, actual) – Check that two primitives/Objects are equal;
* void assertTrue(condition) – Check that a condition is true;
* void assertFalse(condition) – Check that a condition is false;
* void assertNotNull(object) – Check that an object isn’t null;
* void assertNull(object) – Check that an object is null;
* void assertSame(expected, actual) – The assertSame() methods tests if two object references point to the same object;
* void assertNotSame(unexpected, actual) – The assertNotSame() methods tests if two object references not point to the same object;
* void assertArrayEquals(expectedArray, actualArray) – The assertArrayEquals() method will test whether two arrays are equal to each other.

## Example
If we want to test this method


    public class TestClass {

    //This Class Contain All Methods That I Want To Test It.

    public int Add(int num1, int num2){
        return num1+num2;
    }

    public int Sub(int num1, int num2){
        return (num1-num2);
    }

} 

Now we want to make sure that the add() method is working properly, so we will make Unit tests for this method.

To create a Test class on Android Studio, you can press ( Ctrl + Shift + T) in any class (or select the class name and press Alt + Enter, then select Create Test), a menu will appear, you can select "Create New Test", then a wizard will be opened, do not edit any thing and press OK, another wizard will be open, under the "Directory Structure", choose the option which will be similar to this pattern [...\app\src\test\java\com\...] ... do not choose [...\app\src\androidTest\java\com\...]

Now we need to make a Unit tests that makes sure that the usage for the target method is executed properly, so we will create the Unit Test as follows :


    public class TestClassTest {

    @Test
    public void addWithTwoNumberThenReturnResultAsFifteen() throws Exception {
        int input1=10;
        int input2=5;
        int excepected=15;
        // arrange :
        TestClass aClass=new TestClass();
        // act :
        int output=aClass.Add(input1,input2);
        // assert :
        assertEquals(excepected,output);
    }
}
### **Unit test consist of 4 Main pois** :+1: 

* Unit Test Name : the name of the unit test must explain exactly what is happening, because if it failed, you should know what happened from the name of the Unit test in the logs, without looking inside the test code it self, the name should be similar to this pattern: [methodName]With[Input]Then[ ExpectedResult ] () this convention can be changed, but at the end, all the Unit tests must follow one convention that describes what happens

* Arrange : this part we prepare our Objects that will be used in the Unit test
* Act : this part we do the action that will affect the target method

* Assert : this part, we make sure that the expected behavior is done ... proper Unit tests does not have more than ONE assertion statement, and JUnit provides an Assert class that has methods that checks if the result is as we expect, else it will crash and make the Unit test fail

* Notes

      @Test(expected = NullPointerException.class)
      public void nullStringTest() {
      String str = null;
      assertTrue(str.isEmpty());
      }
In this case the test will be executed since we expected this exception. You can specify timeout parameter for long operations and define the value in milliseconds. If the method is not executed within the defined period, the test is considered failed.

    @Test(timeout = 1000)
    public void requestTest() { … }
#
    assertThat(x, is(3));
    assertThat(x, is(not(4)));
    assertThat(list, hasItem("3"));
As their names suggest, is() can be described as “is equal”, is(not()) as “isn’t equal” and hasItem() as a check for elements availability in the list.

* Mockito is used for creating so called mock objects. Their goal is to replace complex objects that can’t be tested or aren’t suitable for tests. There’re two ways to declare them:


    List mockedList = mock(List.class);

 or

    @Mock
    List mockedList;

- Note that in order to use @Mock annotation you should mark your class with @RunWith(MockitoJUnitRunner.class) annotation or call out MockitoAnnotations.initMocks(this); in @Before method:


    @Before
    public void init() {
    MockitoAnnotations.initMocks(this);
    }

#

I would like to tell you about some annotation, also.
Annotations are like meta-tags that you can add to your code and apply them to methods, variables, classes.

* @Test   
The @Test annotation tells JUnit that the public void method to which it is attached can be run as a test case.

* @Before   
Several tests need similar objects created before they can run. Annotating a public void method with @Before let’s JUnit that this method to be run before each Test method.

* @After   
If you allocate some external resources in a @Before method you need to release them after the test runs. Annotating a public void method with @After allows to do it.

* @BeforeClass   
Annotating a public static void method with @BeforeClass allows to be run once before any of the test methods in the class.

* @AfterClass   
This will perform the method after all tests have finished. This can be used to perform clean-up some activities.

* @Ignore   
The @Ignore annotation is used to ignore the test and that test will not be executed.