
**Layout XML**

  For an example implementation, please take a look at the [demo layout xml](laser-native-editor/app/src/main/res/layout/content_editor_test.xml):

The editor toolbar can either be created by yourself or you can use the already cooked layout `R.layout.layout_editor`.

    <com.github.irshulx.Editor
        android:layout_width="match_parent"
        android:id="@+id/editor"
        app:render_type="Editor"
        app:placeholder="Start writing here..."
        android:paddingTop="10dp"
        android:paddingLeft="10dp"
        android:paddingRight="10dp"
        android:layout_height="wrap_content"
        android:paddingBottom="100dp"
    />

**Activity**


	 

 
     @Override
     protected void onCreate(Bundle savedInstanceState) {

        _editor= (Editor) findViewById(R.id.editor);
        _editor.Render();
        
        // below you can use the built-in API's to insert content into the editor

        findViewById(R.id.action_header_1).setOnClickListener(new View.OnClickListener()   {
            @Override
            public void onClick(View v) {
                _editor.UpdateTextStyle(ControlStyles.H1);
            }
        });
    }

For a better view, please refer to the [demo editor activity:](laser-native-editor/app/src/main/java/com/example/mkallingal/qapp/EditorTestActivity.java):
