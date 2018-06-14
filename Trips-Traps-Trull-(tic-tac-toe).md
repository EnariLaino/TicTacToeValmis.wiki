

Tegin trips traps trull mängu.Mäng sobib kõigile, nii lastele kui ka täiskasvanutele.

**Relativelayout is a view group that displays child views in relative positions. The position of each view can be specified as relative to sibling elements (such as to the left-of or below another view) or in positions relative to the parent area (such as aligned to the bottom, left or center).****

<RelativeLayout android:layout_width="match_parent" android:layout_height="wrap_content">

**Textview is a user interface element that displays text to the user. To provide user-editable text. Siit saab seadistada player 1 ja player 2 asukhota mängul.**

`

    <TextView
        android:id="@+id/text_view_p2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentTop="true"
        android:layout_toEndOf="@+id/button_reset"
        android:text="Player 2: 0"
        android:textSize="30sp" />`

**Button is a user interface element the user can tap or click to perform an action. Reset nupp, et mängule restarti teha ja uuesti alustada.**

<Button android:id="@+id/button_reset" android:layout_width="wrap_content" android:layout_height="wrap_content" android:layout_alignParentTop="true" android:layout_toEndOf="@+id/text_view_p1" android:text="reset" />

Linearlayout is a view group that aligns all children in a single direction, vertically or horizontally. You can specify the layout direction with the android:orientation attribute.Selle linearlayouti peal asub kolm ruutu. Kokku tuleb 3 linearlayouti kokku 9 ruudu


<LinearLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1">

    <Button
        android:id="@+id/button_00"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1"
        android:background="@color/colorPrimary"
        android:textSize="60sp"/>

    <Button
        android:id="@+id/button_01"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1"
        android:background="@android:color/white"
        android:textSize="60sp"/>

    <Button
        android:id="@+id/button_02"
        android:layout_width="0dp"
        android:layout_height="match_parent"
        android:layout_weight="1"
        android:background="@color/colorPrimary"
        android:textSize="60sp"/>

</LinearLayout>

****MainActivity.java****




