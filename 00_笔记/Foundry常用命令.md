# 环境配置 windows环境中使用GitBash

1. 下载Foundry
   ```curl -L https://foundry.paradigm.xyz | bash```
2. 安装（新开启一个终端）
   ```foundryup```
3. 如果安装很慢可以使用代理安装
   ```export https_proxy=http://127.0.0.1:你的代理端口```
   ```export http_proxy=http://127.0.0.1:你的代理端口```
   ```foundryup```


# forge常用命令

1. 查看版本
   ```forge --version```
2. 初始化项目
   ```forge init 你的项目名称```
3. 编译
   ```forge build```
4. 测试
   - 整个文件测试
     ```forge test --mp test/TokenTest.sol```
   - 单个用例测试
     ```forge test --mt test_transfer```
   - 查看调用细节（追加 -v/-vv/-vvv..）
     ```forge test --mt test_transfer -v```
5. 安装Openzeppelin 加--no-commit是因为使用git进行项目管理
   ```forge install OpenZeppelin/openzeppelin-contracts```