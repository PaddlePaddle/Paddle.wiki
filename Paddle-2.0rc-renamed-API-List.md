以下表格为Paddle 2.0-rc版本相比Paddle 2.0-beta版本改名称的API列表
| Paddle 2.0-beta API | Paddle 2.0-rc API  |
| -------------- | -------------------  |
| paddle.optimizer.lr_scheduler._LRScheduler| paddle.optimizer.lr.LRScheduler       |
| paddle.optimizer.lr_scheduler.NoamLR | paddle.optimizer.lr.NoamDecay              |
| paddle.optimizer.lr_scheduler.PiecewiseLR| paddle.optimizer.lr.PiecewiseDecay  |
| paddle.optimizer.lr_scheduler.NaturalExpLR| paddle.optimizer.lr.NaturalExpDecay|
| paddle.optimizer.lr_scheduler.ExponentialLR| paddle.optimizer.lr.ExponentialDecay|
| paddle.optimizer.lr_scheduler.InverseTimeLR| paddle.optimizer.lr.InverseTimeDecay|
| paddle.optimizer.lr_scheduler.PolynomialLR| paddle.optimizer.lr.PolynomialDecay|
| paddle.optimizer.lr_scheduler.CosineAnnealingLR| paddle.optimizer.lr.CosineAnnealingDecay|
| paddle.optimizer.lr_scheduler.MultiStepLR| paddle.optimizer.lr.MultiStepDecay|
| paddle.optimizer.lr_scheduler.StepLR| paddle.optimizer.lr.StepDecay|
| paddle.optimizer.lr_scheduler.LambdaLR| paddle.optimizer.lr.LambdaDecay|
| paddle.optimizer.lr_scheduler.ReduceLROnPlateau| paddle.optimizer.lr.ReduceOnPlateau|
| paddle.optimizer.lr_scheduler.LinearLrWarmup| paddle.optimizer.lr.LinearWarmup|
| paddle.manual_seed | paddle.seed|
| paddle.nn.Conv1d | paddle.nn.Conv1D |
| paddle.nn.Conv2d | paddle.nn.Conv2D  |
| paddle.nn.Conv3d| paddle.nn.Conv3D |
|paddle.nn.MaxPool1d | paddle.nn.MaxPool1D|
|paddle.nn.MaxPool2d | paddle.nn.MaxPool2D|
|paddle.nn.MaxPool3d | paddle.nn.MaxPool3D|
|paddle.nn.MaxUnpool1d | paddle.nn.MaxUnpool1D|
|paddle.nn.MaxUnpool3d | paddle.nn.MaxUnpool3D|
|paddle.nn.AvgPool1d | paddle.nn.AvgPool1D|
|paddle.nn.AvgPool2d| paddle.nn.AvgPool2D|
|paddle.nn.AvgPool3d | paddle.nn.AvgPool3D|
|paddle.nn.AdaptiveMaxPool1d| paddle.nn.AdaptiveMaxPool1D|
|paddle.nn.AdaptiveMaxPool2d | paddle.nn.AdaptiveMaxPool2D|
|paddle.nn.AdaptiveMaxPool3d | paddle.nn.AdaptiveMaxPool3D|
|paddle.nn.AdaptiveAvgPool1d| paddle.nn.AdaptiveAvgPool1D|
|paddle.nn.AdaptiveAvgPool2d| paddle.nn.AdaptiveAvgPool2D|
|paddle.nn.AdaptiveAvgPool3d |paddle.nn.AdaptiveAvgPool3D|
|paddle.nn.BatchNorm1d | paddle.nn.BatchNorm1D|
|paddle.nn.BatchNorm2d | paddle.nn.BatchNorm2D|
|paddle.nn.BatchNorm3d | paddle.nn.BatchNorm3D|
|paddle.nn.InstanceNorm1d | paddle.nn.InstanceNorm1D|
|paddle.nn.InstanceNorm2d | paddle.nn.InstanceNorm2D|
|paddle.nn.InstanceNorm3d| paddle.nn.InstanceNorm3D|
|paddle.nn.Dropout2d | paddle.nn.Dropout2D|
|paddle.nn.Dropout3d | paddle.nn.Dropout3D|
|paddle.nn.ConvTranspose1D | paddle.nn.Conv1DTranspose|
|paddle.nn.ConvTranspose2D | paddle.nn.Conv2DTranspose|
|paddle.nn.ConvTranspose3D | paddle.nn.Conv3DTranspose|
|paddle.nn.functional.conv_transpose1d | paddle.nn.functional.conv1d_transpose|
|paddle.nn.functional.conv_transpose2d | paddle.nn.functional.conv2d_transpose|
|paddle.nn.functional.conv_transpose3d | paddle.nn.functional.conv3d_transpose|
|paddle.nn.ReflectionPad2d | paddle.nn.ReflectionPad2D|
|paddle.nn.ReplicationPad1d | paddle.nn.ReplicationPad1D|
|paddle.nn.ReplicationPad2d | paddle.nn.ReplicationPad2D|
|paddle.nn.ReplicationPad3d |paddle.nn.ReplicationPad3D|
|paddle.nn.ZeroPad2d | paddle.nn.ZeroPad2D|
|paddle.nn.ConstantPad1d | paddle.nn.ConstantPad1D|
|paddle.nn.ConstantPad2d | paddle.nn.ConstantPad2D|
|paddle.nn.ConstantPad3d | paddle.nn.ConstantPad3D|
|paddle.nn.functional.logsigmoid | paddle.nn.functional.log_sigmoid |
|paddle.fluid.regularizer.L1Decay/L2Decay | paddle.regularizer.L1Decay/L2Decay |
|paddle.nn.GradientClipByValue | paddle.nn.ClipGradByValue|
|paddle.nn.GradientClipByNorm | paddle.nn.ClipGradByNorm|
|paddle.nn.GradientClipByGlobalNorm | paddle.nn.ClipGradByGlobalNorm|