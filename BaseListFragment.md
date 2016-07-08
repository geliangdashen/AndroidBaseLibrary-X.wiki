支持下拉刷新,底部自动触发加载更多的. 返回pageIndex
示例如下:
```JAVA
public class GoodsListragment extends BaseListFragment {
    private ListView listView;
    JsonArrayAdapter jsonArrayAdapter;

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        return inflater.inflate(R.layout.listview_ptr, null);
    }

    @Override
    public void onViewCreated(final View view, Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        listView = (ListView) view.findViewById(android.R.id.list);

        onRefresh();
    }

    @Override
    protected void onRefresh() {
        XHttp.get("http://shuiguorili.com:8080/goods?type=0&pagesize=10&pageindex=" + 1, new AjaxCallBack() {
            @Override
            public void onSuccess(String t) {
                super.onSuccess(t);
                jsonArrayAdapter = new JsonArrayAdapter(getActivity(), t, R.layout.item_listview_t_i, new String[]{"name"}, new int[]{R.id.tv_name});
                listView.setAdapter(jsonArrayAdapter);
                endRefreshing();
            }
        });
    }

    @Override
    protected void onLoadMore(int pageIndex) {
        XHttp.get("http://shuiguorili.com:8080/goods?type=0&pagesize=10&pageindex=" + (1+pageIndex), new AjaxCallBack() {
                    @Override
                    public void onSuccess(final String t) {
                        super.onSuccess(t);
                        endLoadingMore();
                        try {
                            if (new JSONArray(t).length() > 0) {
                                jsonArrayAdapter.append(t);
                                jsonArrayAdapter.notifyDataSetChanged();
                            }
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                    }
                }

        );
    }

    @Override
    protected int getBGARefreshLayoutID() {
        return R.id.rl_modulename_refresh;
    }


}
```