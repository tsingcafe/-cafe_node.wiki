# 新增接口
### 1、get/mfs/intact 查询modelFile的全量接口，无参数，无缓存。
### 2、get/mfs/part 通过条件查询接口，参数为model，value键值对形式后台组装。例如：checkbox 类型model = NCEI，入参为model = model, value=NCEI 。后台数据带有缓存（内存）。
### 3、接口路径为：工程/get/mfs/intact。例如：/web/get/mfs/intact 
`{
data: {
ensembleMember: [
"NH",
"global",
"r1i1p1"
],
experiment: [
"obs",
"historical",
"reanlys"
],
frequency: [
"mon"
],
institute: [
"NSIDC",
"NCEI",
"NASA-GISS",
"ECMWF"
],
mipTable: [
"OImon",
"Omon"
],
model: [
"obs-Nimbus-7",
"Obs-AVHRR",
"GISS-E2-H",
"GISS-E2-H-CC",
"GISS-E2-R",
"ERA-Interim"
],
modelingRealm: [
"seaIce",
"ocean",
"surface"
],
variableName: [
"sic",
"tos",
"siconc",
"blh"
]
},
success: true
}`
### 4、中心节点数据库指定到ailiyun数据库cafecentral，后期会根据中心节点路由到配置数据库地址。

**### 5、增加平行模式下多参数接口：web/get/mfs/part/multi，参数，checkbox 类型model = NCEI，入参为model = model, value=FGOALS-g2;HadCM3;ACCESS1-3。一个参数时value=ACCESS1-3，不可加 “；” 。例如：web/get/mfs/part/multi?model=model&value=FGOALS-g2;HadCM3;ACCESS1-3**