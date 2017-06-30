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


