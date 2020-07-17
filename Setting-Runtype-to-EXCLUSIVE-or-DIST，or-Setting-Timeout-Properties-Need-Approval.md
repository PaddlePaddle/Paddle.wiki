# 独占，两卡单测及设置TIMEOUT参数需要approval
RD修复单测时，比较喜欢先把单卡单测改成独占或两卡，但会严重增加CI单测时长。
除非必须，否则不建议修改改。
因此，对CMakeLists.txt中的`RUN_TYPE=EXCLUSIVE`和`RUN_TYPE=DIST`字段进行监控，需要有approve才能加。  
根据单测执行规范中“由于单测数量多，可以并行执行的单测，禁止独占执行，单个单测的耗时控制在2分钟以内”。  
其他自定义设置TIMEOUT字段，需要加监控，必须由指定QA approve才能merge。