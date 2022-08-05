Databindingは、findViewById関数を使わずに、レイアウト上のアイテムに対してアクセスができる便利機能

## 初期設定
```gradle
# build.gradle
android{
    ...
    dataBinding {
        enabled = true
    }
    ...
}

dependesnces{...
```
## 使用方法
### layoutファイルについて
RootのLayoutをクリックした状態で、**Alt+Enter**を押し"Convert to data binding layout"を選択することで、layoutファイルをbinding対象にすることができる。<br>
![2022-08-05_18h33_22](https://user-images.githubusercontent.com/51225601/183049003-6736002e-2930-43ec-b8ef-2ba42a622d15.png)<br>
基本的には、以下のようにdataタグが生成されていれば問題ない。
```xml
<layout>
  <data>
  </data>
  <androidx.constraintlayout.widget.ConstraintLayout>
  ...
</layout>
```
### Javaファイルでの変更点について
MainActivityという名前であれば、"ActivityMainBinding"という名前のクラスが自動生成されます。

```Java
// MainActicity.java

public class MainActivity extends AppCompatActivity {
    private TextView outputView;
    private EditText inputName;
    private ActivityMainBinding mBinding;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        mBinding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(mBinding.getRoot());
        outputView = findViewById(R.id.output_view);
        inputName = findViewById(R.id.input_name);
    }

    public void greet(View V){
        String name = inputName.getText().toString().trim();
        if(name.length() > 0){
            outputView.setText("Hello " + name + "!\nNice to see you!");
        }
    }
}

```
注意する点としては、**setContentView(R.layout.activity_main);の書き換えを忘れてはいけない**という事である。<br>
これを忘れると、何も適用されずに悲しい思いをする。

### TODO:Fragmentの場合