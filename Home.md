<* 侧滑  following 跟随移动>
    
   public class TabsActivity extends BaseActivity{
  @Override
    public void initLoad(LoadView.Builder builder) {
        slideLeftView = new SlideLeftView(this);
        builder.setSlideMenu(SlideMenu.Slide.LEFT, slideLeftView);
        builder.swipeBack = false;
        builder.hasToolbar = false;
    }
}

public class SlideLeftView extends BaseSlideView {

    public SlideLeftView(Activity activity) {
        super(activity);
    }

    @Override
    public int getLayoutId() {
        return R.layout.slide_menu_layout;
    }


    @Override
    public void initView() {
        following = false;
    }


}
