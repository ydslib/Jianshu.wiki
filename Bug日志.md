## 1 fragment+viewpager+tablayout嵌套fragment+viewpager+tablayout左右滑动后内部fragment显示空白

解决方法：使用getChildFragmentManager()
```
mAdapter = new BaseTabFragmentPagerAdapter(getChildFragmentManager(),mFragmentList);
mViewPager.setAdapter(mAdapter);
```
