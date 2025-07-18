Welcome to the LLM-MCP-RAG-Typescript wiki!


## Sample Data 

```shell
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "inception",
  "language": "zh",
  "content": "标题：盗梦空间\n导演：克里斯托弗·诺兰\n年份：2010\n类型：科幻、动作、惊悚\n主演：莱昂纳多·迪卡普里奥、约瑟夫·高登-莱维特、艾伦·佩吉、汤姆·哈迪、渡边谦、希里安·墨菲\n\n《盗梦空间》（Inception）是一部由英美导演克里斯托弗·诺兰编剧并执导的科幻动作片，于2010年上映。影片因其复杂的叙事结构、震撼的视觉效果以及对现实、时间和梦境的哲学性探讨而迅速获得全球认可。\n\n故事讲述了多姆·柯布（莱昂纳多·迪卡普里奥 饰）——一名擅长“潜入梦境”窃取潜意识中秘密的高手。他因为犯罪指控成为美国的通缉犯，无法回家与孩子团聚。\n\n某天，他得到一个机会：只要能完成一次“植入”（Inception）——即在别人梦中植入一个想法而不被察觉——他的罪名就可以被撤销。为此，他召集了一支专业团队，包括执行人亚瑟（约瑟夫·高登-莱维特）、梦境设计师阿里阿德涅（艾伦·佩吉）、伪装者艾姆斯（汤姆·哈迪）以及药剂师尤瑟夫（迪利普·劳）。他们的目标是对企业继承人罗伯特·费舍尔（希里安·墨菲）进行植入操作。\n\n影片构建了“梦中梦”的多层结构，随着团队深入不同梦境层次，时间变得越来越缓慢，现实变得愈加模糊不清。他们使用的关键道具是“图腾”——一种用来检验是否身处梦境的小物件。\n\n在执行任务过程中，柯布不断被已故妻子玛尔（玛丽昂·歌迪亚 饰）的幻象干扰。玛尔的出现象征着柯布未解的内疚与悲伤，为这部智性叙事增添了深刻的情感层次。\n\n《盗梦空间》在票房和口碑上均获得巨大成功，共获得八项奥斯卡提名，并赢得了包括最佳摄影、最佳音效剪辑、最佳音效混音和最佳视觉效果在内的四项大奖。汉斯·季默为本片创作的配乐更是为影片的氛围增色不少。\n\n影片的结尾充满争议。当柯布回到家中转动图腾时，镜头在图腾是否会倒下的瞬间切黑，留下观众对他是否还在梦中的无限遐想。\n\n《盗梦空间》被广泛认为是21世纪最具思想性和影响力的电影之一，以其原创性、技术成就和叙事野心而备受赞誉。"
}
'
```


```shell
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "interstellar",
  "language": "zh",
  "content": "标题：星际穿越\n导演：克里斯托弗·诺兰\n年份：2014\n类型：科幻、剧情、冒险\n主演：马修·麦康纳、安妮·海瑟薇、杰西卡·查斯坦、迈克尔·凯恩\n\n《星际穿越》讲述了地球即将毁灭，前 NASA 飞行员库珀带领科学家团队穿越虫洞，寻找人类新家园的故事。影片以时间膨胀、引力、亲情等多重主题交织，呈现宏大的宇宙奇观。\n\n影片强调“爱是一种能跨越维度的力量”，尤其在父女情感线中体现得尤为深刻。最终，库珀穿越五维空间，与女儿墨菲完成心灵呼应。\n\n《星际穿越》凭借其硬核科幻、情感深度和视觉震撼，成为当代最具影响力的科幻巨作之一。"
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "the-godfather",
  "language": "zh",
  "content": "标题：教父\n导演：弗朗西斯·福特·科波拉\n年份：1972\n类型：犯罪、剧情\n主演：马龙·白兰度、阿尔·帕西诺、詹姆斯·凯恩\n\n《教父》是一部改编自马里奥·普佐同名小说的黑帮电影，是电影史上最经典的作品之一。影片讲述了意大利移民家族柯里昂家族的权力更迭过程，展现了家族、忠诚、腐败与复仇等主题。马龙·白兰度饰演的维托·柯里昂塑造了一个极具魅力的黑帮领袖形象。\n\n电影在奥斯卡奖中获得最佳影片、最佳男主角和最佳改编剧本等多个奖项，是黑帮题材的标杆作品。"
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "the-godfather",
  "language": "en",
  "content": "Title: The Godfather\nDirector: Francis Ford Coppola\nYear: 1972\nGenre: Crime, Drama\nCast: Marlon Brando, Al Pacino, James Caan\n\nThe Godfather is a landmark mafia film based on Mario Puzo’s novel. It follows the powerful Corleone family'\''s internal dynamics and their rise and fall in the American underworld. Themes of loyalty, power, family, and violence run deep throughout the narrative. Brando’s portrayal of Don Vito Corleone remains one of cinema’s most iconic performances.\n\nThe film won Academy Awards for Best Picture, Best Actor, and Best Adapted Screenplay, and is considered one of the greatest films of all time."
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "the-matrix",
  "language": "zh",
  "content": "标题：黑客帝国\n导演：沃卓斯基姐妹\n年份：1999\n类型：科幻、动作\n主演：基努·里维斯、劳伦斯·菲什伯恩、凯瑞-安·莫斯\n\n《黑客帝国》是一部影响深远的科幻动作片，讲述了主人公尼奥从普通人觉醒为“救世主”的过程。他发现现实世界其实是由人工智能控制的人造虚拟世界“矩阵”。\n\n影片以哲学、科技和反乌托邦题材闻名，标志性的子弹时间摄影技术和黑色风格成为视觉经典。《黑客帝国》被广泛认为是21世纪最具影响力的科幻电影之一。"
}
'
```


```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "the-matrix",
  "language": "en",
  "content": "Title: The Matrix\nDirector: The Wachowskis\nYear: 1999\nGenre: Science Fiction, Action\nCast: Keanu Reeves, Laurence Fishburne, Carrie-Anne Moss\n\nThe Matrix is a groundbreaking sci-fi action film that explores the illusion of reality and the power of choice. Neo, a computer hacker, discovers the real world is a simulated reality created by machines. With help from Morpheus and Trinity, he fights to liberate humanity.\n\nKnown for its philosophical depth and innovative visual effects (like bullet time), the film redefined the genre and became a cultural phenomenon."
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "the-dark-knight",
  "language": "zh",
  "content": "标题：黑暗骑士\n导演：克里斯托弗·诺兰\n年份：2008\n类型：动作、犯罪、剧情\n主演：克里斯蒂安·贝尔、希斯·莱杰、加里·奥德曼\n\n《黑暗骑士》是诺兰“蝙蝠侠三部曲”的第二部，以其黑暗、写实的风格和深刻的道德探讨而闻名。影片中的小丑由希斯·莱杰饰演，成为影史上最令人难忘的反派之一。\n\n影片围绕正义、混乱、牺牲展开，对超级英雄类型片进行了深度升华，赢得了全球观众与评论界的高度评价。"
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "the-dark-knight",
  "language": "en",
  "content": "Title: The Dark Knight\nDirector: Christopher Nolan\nYear: 2008\nGenre: Action, Crime, Drama\nCast: Christian Bale, Heath Ledger, Gary Oldman\n\nThe Dark Knight is the second installment in Nolan'\''s Batman trilogy. The film explores moral ambiguity, justice, and chaos as Batman faces the Joker—a ruthless agent of anarchy played by Heath Ledger in an Oscar-winning role.\n\nRenowned for its intense realism and psychological complexity, the movie is regarded as one of the greatest superhero films ever made."
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "joker",
  "language": "zh",
  "content": "标题：小丑\n导演：托德·菲利普斯\n年份：2019\n类型：剧情、心理\n主演：华金·菲尼克斯、罗伯特·德尼罗\n\n《小丑》是一部黑暗的心理剧，描绘了亚瑟·弗莱克从一名社会边缘人逐渐蜕变为“哥谭小丑”的过程。\n\n影片探索了社会冷漠、精神疾病与暴力的交集，引发了强烈社会讨论。华金·菲尼克斯凭此片赢得奥斯卡最佳男主角。"
}
'
```

```
curl --location 'http://localhost:3000/api/knowledge' \
--header 'Content-Type: application/json' \
--data '{
  "category": "movie",
  "title": "joker",
  "language": "en",
  "content": "Title: Joker\nDirector: Todd Phillips\nYear: 2019\nGenre: Drama, Psychological Thriller\nCast: Joaquin Phoenix, Robert De Niro\n\nJoker tells the story of Arthur Fleck, a mentally troubled comedian marginalized by society, who descends into madness and becomes the infamous villain of Gotham City.\n\nThe film delivers a haunting portrayal of alienation and societal neglect. Joaquin Phoenix won the Academy Award for Best Actor for his powerful performance."
}
'
```