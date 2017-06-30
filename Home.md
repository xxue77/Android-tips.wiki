## 设置ViewPager的导航栏的tab在滑动时字体颜色渐变
其实很简单，只要实现ViewPager.onPageChangedListener的opPageScrolled方法即可
```
     @Override
        public void onPageScrolled(int position, float positionOffset, int positionOffsetPixels) {
            currentPosition = position;
            currentPositionOffset = positionOffset;

            if(currentPosition>=0&&currentPosition<tabCount-1){
                setTabColorChange(position, 1 - positionOffset);
                setTabColorChange(position + 1, positionOffset);
            }

            invalidate();
            for (ViewPager.OnPageChangeListener listener : delegatePageListeners) {
                if (listener != null) {
                    listener.onPageScrolled(position, positionOffset, positionOffsetPixels);

                }
            }

        }
```
值得注意的是从左往右滑动的时positionOffset时由0变成1，向左滑动时则由1变成0.
* 设置Tab字体颜色渐变
```    
protected void setTabColorChange(int position, float positionOffset) {
        getTextInTab(tabsContainer.getChildAt(position)).setTextColor(
                rationColors(getResources().getColor(R.color.s1), getResources().getColor(R.color.s8), positionOffset));

    }
```
* 颜色渐变函数
```
 private int rationColors(int startColor, int endColor, float ratio) {
        final float ration = 1f - ratio;
        float r = (Color.red(startColor) * ratio)
                + (Color.red(endColor) * ration);
        float g = (Color.green(startColor) * ratio)
                + (Color.green(endColor) * ration);
        float b = (Color.blue(startColor) * ratio)
                + (Color.blue(endColor) * ration);
        return Color.rgb((int) r, (int) g, (int) b);
    }
```
要是还想在滑动完成或者选定页面时设置字体变大时，只需重写
```
 @Override
        public void onPageSelected(int position) {
            for (ViewPager.OnPageChangeListener listener : delegatePageListeners) {
                if (listener != null) {
                    listener.onPageSelected(position);
                }
            }
            changeTabSize(position);
        }

```
* Tab字体改变
```
private void changeTabSize(int position) {
        for (int i = 0; i < tabsContainer.getChildCount(); i++) {
            TextView textView = getTextInTab(tabsContainer.getChildAt(i));
            if (position == i) {
                textView.setTextSize(COMPLEX_UNIT_DIP, 18);
                textView.setTextColor(getResources().getColor(R.color.s1));
            } else {
                textView.setTextSize(COMPLEX_UNIT_DIP, 17);
                textView.setTextColor(getResources().getColor(R.color.s8));
            }
        }
    }

```
