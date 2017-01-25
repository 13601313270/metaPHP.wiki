# 第一步：设置接收请求的php地址
![](https://raw.githubusercontent.com/13601313270/metaPHPTest/develop/wikiwebHooks.png)
这个地址将是触发计算机执行代码编写的触发点，这个地址官方的demo是

[官方demo](https://github.com/13601313270/metaPHPTest/blob/38d834fc72bbe638b79cf47a68eb1092c4b47dd4/githubAction.php)

这个地址是一个最简化的地址，我未来仍将在在很多阶段通过触发这个文件，来验证新开发的功能。可以查看这个文件的history，也是了解我开发进展的号方法。
如果你也想使用metaPHP，不妨在这个文件的这个版本的基础上扩展
```php
<?php
/**
 * Created by PhpStorm.
 * User: 王浩然
 * Date: 2017/1/23
 * Time: 下午2:56
 */
ini_set('display_errors', 1);
error_reporting(E_ALL ^ E_NOTICE);
include_once('./include.php');//这个文件加载的是你的网站框架的运行时,metaPHP只有读懂运行时,才能执行编码
include_once('./metaPHP/githubAction.php');
class temp extends githubAction{
    //metaPHP操作的本地分支,metaPHP所有的编码操作都将以这个分支作为核心
    //(metaPHP编写的代码不推荐直接应用在master分支上,而是通过人为检查后再人工合并)
    public $runLocalBranch = 'develop';
    //你的网站的本地目录
    public $webRootDir = '/var/www/html/metaPHPTest';
    //metaPHP将生成一些,不属于你的网站的代码,这个属性定义了这些代码的存储路径
    public $cachePath = '/var/www/html/metaPHPTest/metaPHPCacheFile';
    public function run()
    {
        $response = json_decode(file_get_contents('php://input'));
        if(!in_array($response->ref,array(
            'refs/heads/master',
            'refs/heads/develop'
        ))){
            exit;
        }
        /*
        一个官方建议的操作流程是
        1.切换到develop
        2.pull拉下最新代码
        3.执行一系列的操作,官方demo就是放在main函数中
        4.所有操作完成后,切换回develop分支
        这样可以保证所有操作都是以develop为核心
        */
        $this->checkout($this->runLocalBranch);
        parent::pull();
        $this->main();
        $this->checkout($this->runLocalBranch);
    }
    public function main(){
    }
}
$a = new temp();
$a->run();

```

# 服务器webhooks设置
如果是php触发github的操作，执行php的linux用户必须拥有对应的权限，下面以apache服务器为例

sudo -u apache ssh-keygen -t rsa -C "apacheGithub"

给apache生成一个ssh的key，将生成的公钥复制到github网站设置中

以apache的身份执行一次pull请求

sudo -u apache git pull

遇到提示输入yes


sudo -u apache git config --global user.email "wanghaoran5555@sohu.com"

sudo -u apache git config --global user.name "metaPHPRobot"

给apache用户设置发送账号密码
.git/config文件
[user]
        email=wanghaoran5555@sohu.com
        name=metaPHPRobot