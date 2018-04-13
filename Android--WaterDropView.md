* ## 创建对象 
> * ### mainfast.xml  
<pre>
    <code>
     &lt;com.han.waterdropview.WaterDropView
        android:id="@+id/mWaterDropView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"  /&gt;

    </code>
</pre>

> * ### Java  
<pre class="java">
 <code>
      WaterDropView mWaterDropView = new WaterDropView();

 </code>
</pre>
> * ## 添加数据 删除数据

<pre class="java">
 <code>
        //添加全部数据 
        mWaterDropView .setData(List&lt;T&gt; data);
        //添加单个数据
        mWaterDropView .addData(Object);
        //删除数据
        mWaterDropView .removeData(T data);
        //某条下标的数据
        mWaterDropView .removeData(int index);

 </code>
</pre>

> * ## 添加监听
<pre class="java">
 <code>
         //点击事件
        mWaterDropView .setOnItemClickListener(new WaterDropView.OnItemClickListener() {
            @Override
            public void onItemClickListener(WaterDropView aview, int item, Object mdata) {
                //处理点击事件
                //aview.removeData(mdata);
            }
        });

        //对于传过去的数据图片加载的时候对数据进行处理
        mWaterDropView .setDataProcessing(new WaterDropView.BaseDataProcessing() {
            /**
             * 处理图片
             * @param imageView
             * @param object
             * @param index
             * @return
             */
            @Override
            public int getImageId(ImageView imageView, Object object, int index) {
                return R.mipmap.pic_water;//返回图片ID  或者返回 自己对image处理 
            }

            /**
             * 处理文字数据
             * @param textView
             * @param object   数据
             * @param index    当前第几条数据
             * @return
             */
            @Override
            public CharSequence getText(TextView textView, Object object, int index) {
                // textView.setTextColor(0xFF000000);
                return super.getText(textView, object, index) + " c";//返回文字
            }
        });
 </code>
</pre>


