###MultipleTouchGestrueListener

```java

		findViewById(R.id.button).setOnClickListener(new View.OnClickListener() {
			
			@Override
			public void onClick(View v) {
				tv.setTranslationX(0);
				tv.setTranslationY(0);
				tv.setScaleX(1);
				tv.setScaleY(1);
			}
		});
		tv.setOnTouchListener(new MultipleTouchGestrueListener() {
			
			@Override
			public void onTouch(MotionEvent event) {
				System.out.println("onTouch:"+event);
			}
			
			@Override
			public void onScale(PointF downPointf, float scale) {

				System.out.println("onScale:"+scale);
				tv.setScaleX(scale);
				tv.setScaleY(scale);
			}
			
			@Override
			public void onDrag(PointF downPointf, PointF dragPointf) {
				tv.setTranslationX(dragPointf.x);
				tv.setTranslationY(dragPointf.y);
			}
		});

```