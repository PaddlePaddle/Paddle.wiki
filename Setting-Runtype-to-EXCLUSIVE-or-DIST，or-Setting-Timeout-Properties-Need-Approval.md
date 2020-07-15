# 独占，两卡单测及设置TIMEOUT参数需要approval
RD修复单测时，比较喜欢先把单卡单测改成独占或两卡，但会严重增加CI单测时长。
除非必须，否则不建议修改改。
因此，对CMakeLists.txt中的`RUN_TYPE=EXCLUSIVE`和`RUN_TYPE=DIST`字段进行监控，需要有approve才能加。