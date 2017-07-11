# 子网站与实际目录对应
- www.paddlepaddle.org: 
  - site/home2
  - https://github.com/PaddlePaddle/portal.git
- doc.paddlepaddle.org: 
  - site/exp
  - https://github.com/Superjom/paddle.docs.git
- models.paddlepaddle.org: 
  - site/models
  - https://github.com/Superjom/paddle.models.git

所有的git需要迁回到 paddlepaddle ，后续统一整理

# 上线流程
- 目前开放 exp.paddlepaddle.org 域名作为测试用
- 先用 exp 测试服务，没有问题后修改 proxy 将服务迁回到正式域名

