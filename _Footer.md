# 新增接口
## 1、get/mfs/intact 
##    查询modelFile的全量接口，无参数，无缓存。
## 2、get/mfs/part 通过条件查询接口，参数为model，value键值对形式后台组装。例如：checkbox 类型model = NCEI，入参为model = model， 
##    value=NCEI 。后台数据带有缓存（内存）。
3