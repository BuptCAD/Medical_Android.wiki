Welcome to the Medical_Android wiki!

API 接入举例：
接口url:~/framework/hospital/hospital_section_list/ 作用是展示某医院的科室列表，参数为医院ID

#接入步骤：
##1.在Constant类中新建常量： public static final String API_HOSPITAL_SECTION_LIST = HOST + "/framework/hospital/hospital_section_list/";
##2.在在需要展示科室列表的Order2_Activity中建立一个类似的方法：


         private void sections() {
                                              CustomRequest objectRequest = new    CustomRequest(Request.Method.POST,       Constant.API_HOSPITAL_SECTION_LIST, null,
                    new Response.Listener<JSONObject>() {
                    @Override
                    public void onResponse(JSONObject jsonObject) {
                        Log.d("TAG-response", jsonObject.toString());
                        String itemsStr = null;

                        ／／将json字符串转化为实体对象（Section）
                        try {
                            itemsStr = jsonObject.get("datum").toString();
                            items = JSON.parseObject(itemsStr, new TypeReference<List<Section>>() {
                            });
                            adapter.notifyDataSetChanged();
                        } catch (JSONException e) {
                            e.printStackTrace();

                        } finally {

                        }
                    }
                }

                , new Response.ErrorListener()

        {
            @Override
            public void onErrorResponse(VolleyError volleyError) {
                Log.d("TAG-error", volleyError.toString());
            }
        }

        );
        MedicalApplication.getInstance().

                addToRequestQueue(objectRequest);

    }
需要注意的是注释的那一行： ／／将json字符串转化为实体对象（Section）
转化为实体对象是为了方便展示（适配器好写）适配器类似这样：


 ／／ adapter = new BaseAdapter() {
            @Override
            public int getCount() {
                return items.size();
            }

            @Override
            public Section getItem(int position) {
                return items.get(position);
            }

            @Override
            public long getItemId(int position) {
                return position;
            }

            @Override
            public View getView(int position, View convertView, ViewGroup parent) {
                TextView text = new TextView(Order2_Activity.this);
                Section section = getItem(position);
                text.setText(section.getSectionName());
                text.setPadding(50, 50, 0, 50);
                text.setTextColor(android.graphics.Color.rgb(0, 0, 0));
                text.setTextSize(15);
                return text;
            }
        };
展示的时候数据时封装好的实体section，这里想展示名字就ssection.getSectionName()，当要展示的字段量大时很方便。