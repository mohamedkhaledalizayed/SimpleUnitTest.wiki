## **Some notes about unit test**

* Unit testing for Android can be classified into:

1. Local unit tests - tests which can run on the JVM.
2. Instrumented unit tests - tests which require the Android system.

## Local unit test
1-You do not need to learn any framework to start Unit testing, there are many testing frameworks out there, like Mockito or PowerMock or Robolectric, each framework is available to solve a problem that will exist if the code is not designed to be testable .

2-TDD (Test Driven Development) is a way of Development where we write the test code first, then we write the code that passes these tests ... this skill is a different skill than Unit testing.

3-A Unit test is a "method" that tests the behavior of another method with certain input, so we can have multiple Unit tests for a single method, each Unit test is testing the result of the target method after giving it a certain input.
# Assertions

JUnit provides overloaded assertion methods for all primitive types and Objects and arrays (of primitives or Objects). The parameter order is expected value followed by actual value. Optionally the first parameter can be a String message that is output on failure. There is a slightly different assertion, assertThat that has parameters of the optional failure message, the actual value, and a Matcher object. Note that expected and actual are reversed compared to the other assert methods.

# JUnit framework has set of basic assets:

* void assertEquals(expected, actual) – Check that two primitives/Objects are equal;
* void assertTrue(condition) – Check that a condition is true;
* void assertFalse(condition) – Check that a condition is false;
* void assertNotNull(object) – Check that an object isn’t null;
* void assertNull(object) – Check that an object is null;
* void assertSame(expected, actual) – The assertSame() methods tests if two object references point to the same object;
* void assertNotSame(unexpected, actual) – The assertNotSame() methods tests if two object references not point to the same object;
* void assertArrayEquals(expectedArray, actualArray) – The assertArrayEquals() method will test whether two arrays are equal to each other.
* void assertThat

# Example

    @Test
    public void testAssertThatHasItems() {
    assertThat(Arrays.asList("one", "two", "three"), hasItems("one", "three"));
    }

    @Test
    public void testAssertThatEveryItemContainsString() {
    assertThat(Arrays.asList(new String[] { "fun", "ban", "net" }), everyItem(containsString("n")));
    }

    @Test
    public void testAssertThatHamcrestCoreMatchers() {
    assertThat("good", allOf(equalTo("good"), startsWith("good")));
    assertThat("good", not(allOf(equalTo("bad"), equalTo("good"))));
    assertThat("good", anyOf(equalTo("bad"), equalTo("good")));
    assertThat(7, not(CombinableMatcher.<Integer> either(equalTo(3)).or(equalTo(4))));
    assertThat(new Object(), not(sameInstance(new Object())));
    }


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

## Challenge of unit testing

A  Unit test should test a class in isolation. The achievement of this goal is completed because many Java classes depends on other classes. For solving this problem we use test doubles.

## Short introduction to Mockito framework

Mockito is a popular mock framework which can be used with JUnit. Mockito allows you to create and configure mock objects.

# Adding mockito as dependency to the project

If you use gradle as your build system, add the following dependency to your build.gradle file.

    dependencies {
    ...
    testCompile 'org.mockito:mockito-core:1.10.19'
    }

# Using the Mockito API
# Creating and configuring mock objects

Mockito allows use static mock() method for creating mock objects.

    MyClass test = Mockito.mock(MyClass.class);
or

    @RunWith(MockitoJUnitRunner.class)
    public class MockitoTest  {
     @Mock MyClass test;
     ...
    }

# 

The #when(…).thenReturn(…) call allows to set up specific condition and return values for this term. You can also use methods like anyInt(), anyFloat(), anyList(), etc  to define an independency of input value and the method must return the certain value.
# Examples

    @Test
    public void testGetMockedCoffeeId()  {
     //  create mock
    Coffee coffee = Mockito.mock(Coffee .class);
  
     // define return value for method getCoffeeId()
     when(test.getCoffeeId()).thenReturn(43);
  
     // use mock in test
     assertEquals(test.getCoffeeId(), 43);
    }

// Demonstrates the return of multiple values

     @Test
     public void testMultipleValues() {
     List<String> list = new ArrayList<>();
     list.add("first");
     list.add("second");
     Iterator<Integer> iterator = Mockito.mock(Iterator.class);
     when(iterator.next()).thenReturn(0).thenReturn(1);
     assertEquals(list.get(0), list.get(iterator.next()));
     assertEquals(list.get(1), list.get(iterator.next()));
     }

// this test demonstrates how to return values based on the input

     @Test
     public void testReturnValueDependentOnMethodParameter()  {
     final String MOCKITO = "mockito";
     final String ESPRESSO = "espresso";
     final int MOCKITO_INT = 1;
     final int ESPRESSO_INT = 2;
     Comparable comparable = mock(Comparable.class);
     when(comparable.compareTo(MOCKITO)).thenReturn(MOCKITO_INT);
     when(comparable.compareTo(ESPRESSO)).thenReturn(ESPRESSO_INT);
     assertEquals(MOCKITO_INT, comparable.compareTo(MOCKITO));
     assertEquals(ESPRESSO_INT, comparable.compareTo(ESPRESSO));
     }

// this test demonstrates how to return values independent of the input value
   
  @Test
     public void testReturnValueInDependentOnMethodParameter()  {
     Comparable comparable = mock(Comparable.class);
     when(comparable.compareTo(anyInt())).thenReturn(-1);
     
     //assert
     assertEquals(-1 ,c.compareTo(9));
     }

// return a value based on the type of the provide parameter

     @Test
     public void testReturnValueInDependentOnMethodParameter()  {
     Comparable c= mock(Comparable.class);
     when(c.compareTo(isA(String.class))).thenReturn(0);
     
     //assert
     Todo todo = new Todo(5);
     assertEquals(todo ,c.compareTo(new String(“test”)));
     }

#

The #doReturn(…).when(…).methodCall works similar but is useful for void methods.

# Example

     @Test
     public void spyLinkedListTest() {
     // Lets mock a LinkedList
     List list = new LinkedList();
     list.add("first");
     list.add("second");
     List spy = Mockito.spy(list);
     //You have to use doReturn() for stubbing
     doReturn("foo").when(spy).get(0);
     when(spy.get(0)).thenReturn("foo");
     assertEquals("foo", spy.get(0));
     }

# Verify the calls on the mock objects
You can also use verify() method  to ensure that the method was called.

     @Test
     public void verifyTest() {
     // create and configure mock
     Coffee coffee = mock(Coffee.class);
     when(coffee.getId()).thenReturn(43);
     // call method testing on the mock with parameter 12
     coffee.setId(12);
     coffee.getId();
     coffee.getId();
     // now check if method testing was called with the parameter 12
     verify(coffee).setId(Matchers.eq(12));
     // was the method called twice?
     verify(coffee, times(2)).getId();
     // other alternatives for verifiying the number of method calls for a method
     verify(coffee, never()).setDescription("never called");
     verify(coffee, atLeastOnce()).getId();
     verify(coffee, atLeast(2)).getId();
     verify(coffee, times(5)).setName("called five times");
     verify(coffee, atMost(2)).getId();
     }


# Limitations

1.Final classes
2.Anonymous classes
3.Primitive types

# 

# Robolectric

#

Unit testing has been particularly difficult in Android, although with Robolectric it is much easier.

This library also allows you to mock the Android SDK by removing the stubs that throw RuntimeExceptions.

Robolectric is a unit testing library that allows you to run  your test in a Java Virtual Machine (JVM). This library also allow you to do Test Driven Development (TDD).

Robolectric replaced all Android classes by so-called shadow objects.

If a method is implemented by Robolectric, it forwards these method calls to the shadow object which act similar to the objects of the Android SDK. If a method is not implemented by the shadow object, it simply returns a default value, e.g., null or 0.

I want to show to you how to configure Robolectric with Android application. The easiest way is updating build.gradle file.

    apply plugin: 'com.android.application'
    android {
    compileSdkVersion 23
    buildToolsVersion "23.0.2"
    defaultConfig {
       minSdkVersion 14
       targetSdkVersion 23
       ...
       useLibrary 'org.apache.http.legacy'
       testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
       ...
    }
    buildTypes {
       release {
           minifyEnabled false
           proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
       }
    }
    }
    dependencies {
    ...
    testCompile 'org.robolectric:robolectric:3.0'
    testCompile 'org.robolectric:shadows-support-v4:3.0'
    }

If you want to use Shadow objects you must add this ‘org.robolectric:shadows-support-v4:3.0’ dependency to your project and useLibrary ‘org.apache.http.legacy’. Probably you know that AndroidHttpClient was removed from the SDK in v23 of the build tools.

After it we can create first Android test with Robolectric. You need to create a new class for it in tests package name (android test package we use for instrumental test, test package we use for local JVM tests). Also need to setup Runner for our class and config.