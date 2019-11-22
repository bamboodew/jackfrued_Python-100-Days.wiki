Welcome to the jackfrued_Python-100-Days wiki!

### 1、《奥特曼打小怪兽》
![](https://raw.githubusercontent.com/bamboodew/jackfrued_Python-100-Days/master/Day009_Object-OrientedProgramming/Ultraman_Fight_Monsters.png)

    # 设定奥特曼的属性：名字、生命值hp、魔法值mp
    ultraman = Ultraman('Luo', 1000, 120)
    # 设定怪兽1的属性：名字、生命值hp
    monster1 = Monster('Di', 250)
    # 设定怪兽2的属性：名字、生命值hp
    monster2 = Monster('Bai', 500)
    # 设定怪兽3的属性：名字、生命值hp
    monster3 = Monster('Wang', 750)
    # 成立怪兽组
    monsters = [monster1, monster2, monster3]
    # 第一回合开始
    fight_round = 1
    # 只要奥特曼和怪兽还活着，就一直战斗
    while ultraman.alive and is_any_alive(monsters):
        print('========第%02d回合========' % fight_round)
        # 随机选择一个活着的小怪兽
        monster = select_alive_one(monsters)
        # 随机选择奥特曼的技能
        skill = randint(1, 10)  # 通过随机数选择使用技能
        # 60%的概率
        if skill <= 6:
            print('%s使用普通攻击打了%s.' % (ultraman.name, monster.name))
            # 使用普通攻击
            ultraman.attack(monster)
            # 随机恢复1~9点魔法值
            print('%s的魔法值恢复了%d点.' % (ultraman.name, ultraman.resume()))

        # 30%的概率
        elif skill <= 9:
            # 如果魔法足够
            if ultraman.magic_attack(monsters):
                # 使用魔法攻击（群伤）
                print('%s使用了魔法攻击.' % ultraman.name)
            # 可能因魔法值不足
            else:
                # 失败
                print('%s使用魔法失败.' % ultraman.name)

        # 10%的概率
        else:
            # 魔法足够，使用究极必杀技
            if ultraman.huge_attack(monster):
                print('%s使用究极必杀技虐了%s.' % (ultraman.name, monster.name))
            # 魔法不足，
            else:
                # 使用普通攻击
                print('%s使用普通攻击打了%s.' % (ultraman.name, monster.name))
                ultraman.attack(monster)
                # 随机恢复1~9点魔法值
                print('%s的魔法值恢复了%d点.' % (ultraman.name, ultraman.resume()))
        # 如果怪兽还活着
        if monster.alive > 0:
            # 怪兽就回击奥特曼
            print('%s回击了%s.' % (monster.name, ultraman.name))
            monster.attack(ultraman)
        # 显示奥特曼和怪兽的属性
        display_info(ultraman, monsters)
        # 增加一个回合
        fight_round += 1

    print('\n========战斗结束========\n')
    if ultraman.alive > 0:
        print('%s奥特曼胜利！' % ultraman.name)
    else:
        print('小怪兽胜利！')

### 2、__str__和__repr__的关系
![](https://raw.githubusercontent.com/bamboodew/jackfrued_Python-100-Days/master/Day009_Object-OrientedProgramming/str_repr_obj.png)

### 3、React
React 是一个用于构建用户界面的 JAVASCRIPT 库。
React 主要用于构建UI，很多人认为 React 是 MVC 中的 V（视图）。
React 起源于 Facebook 的内部项目，用来架设 Instagram 的网站，并于 2013 年 5 月开源。
React 拥有较高的性能，代码逻辑非常简单，越来越多的人已开始关注和使用它。