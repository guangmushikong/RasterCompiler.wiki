- 原始数据
- [x] SRTM
- [ ] Others

- 目标数据

- [x] WebMercator
- [ ] NDS
- [ ] Others

- 工作流
1. 输入数据（例如，北京）
- [x] 定义数据驱动，例如driver = cateye_srtm
- [x] 执行 drvier.Process(imagefile, LonFromTo, LatFromTo)
- [x] 目前，在cateye_srtm中的原始数据是从相关网站上下载数据，或者本地数据; 并且利用gdalmerge将所有影像拼成一张大影像

2. 处理数据
- [x] 定义数据驱动，例如driver = cateye_mercator
- [x] 执行 driver.Process(imagefile, LonFromTo, LatFromTo)
- [x] 目前直接调用的gdal2tiles， LonFromTo, LatFromTo并未用到

3. 输出数据
- [ ] 输出一些需要的相关数据



- 模块(参考)
1. basic：数据下载，解压等

2. drivers： 以“cateye_”开头的模块
- [x] cateye_srtm
- [x] cateye_mercator
- [ ] cateye_nds
- [ ] cateye_others

3. 接口：
- [ ] MapTiler(workroot)
- [ ] MapTiler.run(LonFromTo, LatFromTo) 
