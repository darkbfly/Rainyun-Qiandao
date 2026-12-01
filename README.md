# Rainyun-Qiandao

https://github.com/SerendipityR-2022/Rainyun-Qiandao 的 docker 版，在 arm 和 amd64 平台均可运行

众所周知，雨云为了防止白嫖加入了TCaptcha验证码，但主包对JS逆向一窍不通，纯请求的方法便走不通了。

因此只能曲线救国，使用 **Selenium+OpenCV** 来模拟真人操作。

经不严谨测试，目前的方案验证码识别率高达**99%**~~，不过多次重试最终也能通过验证，那么目的达成~~！

## 相关致谢

本项目的交互式验证码识别（Interactive CAPTCHA Recognition）模块来自项目[RainyunCheckIn@FalseHappiness](https://github.com/FalseHappiness/RainyunCheckIn)。这个项目采用更加强大的黑魔法，允许直接创建完整验证请求，但考虑到浏览器模拟仍然是更加稳定的方法，且维护所需的技术成本和时间成本显著低于逆向工程，故做更新以整合资源、取长补短，在此感谢原作者提供的相关思路和方法。

我也注意到此项目已经有维护者做出了二改、三改版本，本项目的目标仅为满足最简化需求，故不做细化，如果你有相关需求，欢迎使用来自其他维护者的分支版本：

| 作者 | 仓库 | 特性 |
|------|------|------|
| LeapYa | https://github.com/LeapYa/Rainyun-Qiandao | Docker部署+账号独立配置代理 |
| fatekey | https://github.com/fatekey/Rainyun-Qiandao | Docker部署 |
| Jielumoon | https://github.com/Jielumoon/Rainyun-Qiandao | Docker部署+Web面板+多通知渠道+稳定性优化+自动续费 |

## 免责声明

本项目仅供技术交流与学习参考，请严格遵守相关法律法规，切勿将其用于任何商业或非法用途。

将本项目分享到任何**雨云官方相关讨论社区/群组**是极其不明智的行为，请不要这么做！

## 食用方法

### 快速开始
```bash
# 编辑 .env 文件，填入你的雨云账号
# RAINYUN_USER=你的用户名
# RAINYUN_PWD=你的密码

# 构建并运行
docker-compose up --build
```

### 环境变量说明
| 变量名 | 必填 | 默认值 | 说明 |
|--------|------|--------|------|
| RAINYUN_USER | ✅ | - | 雨云用户名 |
| RAINYUN_PWD | ✅ | - | 雨云密码 |
| TIMEOUT | ❌ | 15 | 连接超时等待(秒) |
| MAX_DELAY | ❌ | 90 | 最大随机等待延时(分钟) |
| DEBUG | ❌ | false | 调试模式 |

### 定时任务 (Cron)
```bash
# 每天早上 8 点执行签到
0 8 * * * docker compose -f /path/to/docker-compose.yml run --rm rainyun-qiandao
```