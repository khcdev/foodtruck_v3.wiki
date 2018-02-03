# Android Data Binding

_처음 쓰는 기술관련 공유 글이니 글솜씨가 답이 없어도 양해 부탁 드립니다._

### 데이터 바인딩?
정의 :  응용 프로그램 UI와 비즈니스 논리를 서로 연결하는 프로세스입니다.

웹 프레임워크(react, angular)에서는 jquery를 사용하지 않고 모든 데이터를 바인딩해서 사용한다고 해도 과언이 아니다. 아니, 반드시 그래야만 할정도로 당연시 되어지는 프로세스입니다.
<hr/>


### 데이터 바인딩을 왜 써야 하나?

> ###### 1. findViewId() 를 사용하지 않고 xml에 데이터를 매핑시켜 View를 만들 수 있다.
> ###### 2. 코드의 가독성이 높아진다.
> ###### 3. ListView, RecyclerView등을 이용할때, item을 추가하는 작업도 기존의 방법보다는 조금 더 편하게 할 수 있다.
> ###### 4. 테스트와 모듈화가 쉽고, 뷰와 모델을 연결하기 위해 사용해야 하는 연결 코드를 줄일 수 있다는 장점이 있다.
> ###### 5. MVVM 패턴을 적용하기 위한 기본이다.

데이터 바인딩에 대한 문서를 두부분으로 나누어 먼저 1,2번에 해당하는 내용을 예시로 들어 보겠습니다.


<hr/>

### 데이터 바인딩의 구현

* build.gradle(Module) 수정

        android {
            ....

            dataBinding {
                enabled = true
            }
            ...

        }
* 데이터 바인딩을 할 xml 수정
   > 데이터 바인딩을 사용하기 위해서는 레이아웃 파일의 루트 태그에 'layout'을 추가

        <?xml version="1.0" encoding="utf-8"?>
        <layout
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools">

            <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                tools:context="com.hungryduck.service.foodtruck_v3.MainActivity"
                android:orientation="vertical">

                <TextView
                    android:id="@+id/tv_hello_world"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Hello World!"/>

            </LinearLayout>
        </layout>

* xml data참조
    > xml에서 activity 혹은 데이터 객체에 접근하기 위해서는 \<data> 태그 안에 **\<variable>** 태그를 이용하여 접근합니다.

        <?xml version="1.0" encoding="utf-8"?>
            <layout
                xmlns:app="http://schemas.android.com/apk/res-auto"
                xmlns:tools="http://schemas.android.com/tools">
                <!--데이터 영역-->
                <data>
                    <variable
                        name="activity"
                        type="com.hungryduck.service.foodtruck_v3.MainActivity" />
                </data>
                <!--View 영역-->
                <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"
                    tools:context="com.hungryduck.service.foodtruck_v3.MainActivity"
                    android:orientation="vertical">

                    <TextView
                        android:id="@+id/tv_hello_world"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        <!--바인딩 하는 부분-->
                        android:text="@{activity.helloWorld}" />

                </LinearLayout>
            </layout>
    > 위 코드는 MainActivity를 객체화 하여 데이터 바인딩에 사용한다는 의미 입니다. 
    > activity.{변수 or 메서드} 이런식으로 접근 할 수 있습니다.
    > MainActicity의 helloWorld 변수에 접근하는 예제 입니다.
    > Activity자체를 객체화 할수도 있고, 더 작은 단위의 데이터 단위로 쪼개서 바인딩 할수도 있습니다.

* Java 코드 수정 (MainActivity)

        public class MainActivity extends Activity {
            // xml의 이름에 따라 파스칼 표기법으로 자동 생성되는 클래스
            // activity_main.xml -> ActivityMainBinding.java
            ActivityMainBinding binding;
            public String helloWorld = "hello world! "
            @Override
            protected void onCreate(@Nullable  Bundle savedInstanceState) {
                super.onCreate(savedInstanceState);
                // 기존의 방법대로 setContentView메서드를 호출하는게 아니라 binding객체에 setContentView를 진행합니다. 

                binding = DataBindingUtil.setContentView(this, R.layout.activity_main);

                //setActivity는 xml의 data 영역에 선언한 variable 태그의 네임에 
                의해 자동으로 생성되는 메서드 입니다. acticity라는 name으로 
                지었으므로 자동으로 ActivityMainBinding에 setter가 등록된것입니다. 

                binding.setActivity(this);

            }
            
        }
> 위와 같이 작성한 뒤에 어플리케이션을 실행 해 보면 textview에 hello World! 라는 값이 바인딩 되어 출력됩니다.

* 이벤트 처리
> 변수뿐만 아니라 xml에 이벤트도 처리 할 수 있습니다. 이벤트 처리에는 두가지 방법이 사용됩니다.
> + 메소드 참조
> + 리스너 바인딩
>
> *두개의 차이점은 컴파일 단계에서 구현되냐, 런타임에서 구현되냐의 차이입니다. 메소드 참조는 컴파일 단계에서 리스너가 구현되고, 리스너 바인딩은 런타임에 이벤트가 구현 됩니다. 상황에 맞추어 잘 사용해야 합니다.*

 #####  메소드 참조
> activity에 changeText 메소드에 접근하기 위해 다음과 같이 작성합니다.
> event attribute의 이름은 몇가지 예외를 제외 하면 리스너 메서드의 이름에 따라 결정 됩니다. 
> onClick, onLongClick 등등등.. 
* xml

        <Button
            android:id="@+id/btn_change_text"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:onCLick="@{activity::changeText}"
            android:text="button"/>
* java

        public void changeText(View view){
            //action
        }
> Button view에 changeText메서드를 참조하는 형태의 바인딩이 진행 됩니다. 

##### 리스너 바인딩
> 리스너 바인딩을 사용하면 임의의 데이터 바인딩 식을 실행 할 수 있습니다.
> 리스너 바인딩 에서는 반환값이 리스너의 예상 반환값과 일치해야만 사용 할 수 있습니다. 
* xml

        <Button
            android:id="@+id/btn_change_text"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            <!--() -> 이와같은 식은 람다 표현식을 의미합니다. -->
            android:onCLick="@{() -> }"
            android:text="button"/>
        
* java

        public void changeText(View view){
            //action
        }


### 데이터 바인딩 예제
* activity_main.xml

            <?xml version="1.0" encoding="utf-8"?>
                <layout
                    xmlns:app="http://schemas.android.com/apk/res-auto"
                    xmlns:tools="http://schemas.android.com/tools">

                    <data>
                        <!-- 레이아웃의 data 영역-->
                        <variable
                            name="activity"
                            type="com.hungryduck.service.foodtruck_v3.MainActivity" />
                        <variable
                            name="user"
                            type="com.hungryduck.service.foodtruck_v3.User" />
                    </data>
                    <!-- 레이아웃의 view 영역-->
                    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                        android:layout_width="match_parent"
                        android:layout_height="match_parent"
                        tools:context="com.hungryduck.service.foodtruck_v3.MainActivity"
                        android:orientation="vertical">

                        <TextView
                            android:id="@+id/tv_hello_world"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="Hello World!"/>
                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="@{user.firstName}">
                        </TextView>
                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:text="@{user.lastName}">
                        </TextView>
                        <Button
                            android:id="@+id/btn_change_text"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:onCLick="@{activity::changeText}"
                            android:text="button"/>

                    </LinearLayout>
                </layout>

* MainActivity.java

            ActivityMainBinding binding;

            @Override
            protected void onCreate(@Nullable  Bundle savedInstanceState) {
                super.onCreate(savedInstanceState);
                binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
                binding.setActivity(this);
                binding.setUser(new User("Cha", "KwangHoon"));

            }
            public void changeText(View view){
                if (binding.getUser().getFirstName().equals("Cha")) {
                    binding.setUser(new User("Lee", "Halin"));
                }else{
                    binding.setUser(new User("Cha", "KwangHoon"));
                }
                Toast.makeText(MainActivity.this, "test",Toast.LENGTH_SHORT).show();
            }
* User 

        public class User {
            private String firstName;
            private String lastName;

            public User(String firstName, String lastName) {
                this.firstName = firstName;
                this.lastName = lastName;
            }

            public String getFirstName() {
                return firstName;
            }

            public String getLastName() {
                return lastName;
            }
        }   
