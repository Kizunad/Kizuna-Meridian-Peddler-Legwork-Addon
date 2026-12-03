# 千里腿

本仓提供 `meridian_peddler` 命名空间下的一书三卷九式与蹲马步目录，以及 Minecraft 26.2
伤害类型、数据标签和行脚货郎孙快腿。生存玩家可以当面买卷、火把和干粮，也可卖皮革。

目录维护源只有一份：[technique_catalog.txtpb](shared/src/main/resources/data/meridian_peddler/technique_catalog.txtpb)。
数据结构和接口边界见 [数据目录](docs/wiki/Home.md)、[上游接口](docs/wiki/Integration.md) 和
[验证记录](docs/wiki/Verification.md)。

本地相邻工作区提供 Framework、Technique、Human 与 Damage 依赖。完整检查：

```sh
bash "gradlew" test --no-daemon
bash "gradlew" build --no-daemon
bash "gradlew" :gametest:runGametest --no-daemon
```

正式包通过 Fabric 元数据声明目录，由功法库在服务端启动时发现、解析并合并校验。

## 构建与测试

不需要维护者用的 kz 脚本。装好 JDK 25，把 [Kizuna-Meridian-Mod-Framework](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework) 和本仓克隆到同一个目录，在本仓目录运行：

```sh
python3 ../Kizuna-Meridian-Mod-Framework/scripts/siblings.py
./gradlew test
```

`siblings.py` 克隆缺的兄弟仓，并编好编译时要读的别的仓 JAR。GameTest、客户端验收和提 PR 的约定见[参与开发](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework/blob/main/CONTRIBUTING.md)。
