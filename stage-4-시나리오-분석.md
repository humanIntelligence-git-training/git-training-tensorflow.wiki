# Issue

# Issue

# Issue 12235

**이슈 내용:**

현재의 tf.cast()는 unsafe한 typecast만을 지원하고 있음.

즉, float64 타입의 10000000000을 int32로 cast하면 overflow로 인해 -2147483648가 된다. 

safe한 typecast쪽도 지원하도록 수정할수는 없는지?

**시나리오 분석:**
