# Tuzi Style Schema

schema_version: v1
corpus_scope: single supplied sample, Chinese narrative prose, sufficient length
profile_type: single-work or single-period composite inferred from one continuous sample

voice_layer:
  narrator_person: third
  focalization: fixed
  narrator_distance: medium
  narrator_intrusion: medium
  meta_narrative_tendency: weak
  attitude_tone: ironic
  evidence:
    narrator_distance:
      - text: "直到这时，全神贯注的卡特琳娜才惊觉，这个蠢节目居然浪费了她这么多时间。"
        locator: "第01章，中段"
      - text: "她的嘴角扬起弧线，眼睛睁大得像个灯泡。"
        locator: "第02章，后段"
    narrator_intrusion:
      - text: "像卡特琳娜这样近年来声名鹊起，业务强悍，外形条件又非常出色的海盗，这意味着两大笔不菲的收入。"
        locator: "第01章，前段"
      - text: "他穿得像个还没被烧坏的引擎。"
        locator: "第03章，前段"
    attitude_tone:
      - text: "对于平日忙着跟各种危险打交道的走私海盗来说，这种悠闲的时刻可不多见。"
        locator: "第01章，前段"
      - text: "我的名气已经传到太空垃圾回收厂了吗？"
        locator: "第03章，前段"

syntax_layer:
  sentence_length_band: medium
  sentence_rhythm: alternating
  paragraph_length_band: medium
  pause_preference: mixed
  dialogue_ratio_band: medium
  evidence:
    typical_long_sentence:
      - text: "这位软体女士声称，那位地球游客当着她的面一直在吃果冻布丁这种恶意隐喻软体星人的食物，还把没吃完的部分用透明塑料膜包了起来……"
        locator: "第01章，真人秀段落"
    typical_short_sentence:
      - text: "她是谁？"
        locator: "序章"
      - text: "别打岔。"
        locator: "第02章，前段"

rhetoric_layer:
  metaphor_density_band:
    band: medium
    confidence: medium
  imagery_focus: mixed
  abstraction_level: concrete
  rhetorical_moves:
    repetition: occasional
    contrast: signature
    understatement: occasional
    leap: signature
  evidence:
    metaphor_example:
      - text: "眼睛睁大得像个灯泡。"
        locator: "第02章，后段"
      - text: "有个人穿得像个灯箱，有个人穿得像一堆缠在一起的缆绳。"
        locator: "第03章，前段"
    rhetorical_move_example:
      - text: "这可类比的是：放荡的地球文化里用纳入行为来表现性爱，比如地球人常说的‘男性刺杀女性’那样。"
        locator: "第01章，真人秀段落"
      - text: "我可是检索了1467个葬礼片段和474个被抢走糖果的小孩的音效。"
        locator: "第01章，新奇哭泣段落"

progression_layer:
  scene_driver: mixed
  reveal_speed: fast
  conflict_visibility: high
  ending_habit: suspension
  evidence:
    progression_example:
      - text: "委托、排程、时间压力和现场挑衅在一章内连续叠加。"
        locator: "第02章后半至第03章开头"
    ending_example:
      - text: "这群人的头儿，他的穿着品味是他们中间最好的，他穿得像个还没被烧坏的引擎。"
        locator: "第03章，冲突前"
      - text: "这时，她背后传来一个古怪而扭曲的声音。"
        locator: "第02章，结尾"

lexicon_profile:
  positive_features:
    - 程序化世界细节和交易细节并用
    - 粗粝口语与正式术语并置
    - 角色绰号、职业称呼、器械名、费用名带来真实感
    - 形容多靠具体物件和动作而非抽象评价
  hard_incompatibilities:
    - 抒情化长段氛围铺陈
    - 纯古风或纯文艺腔
    - 没有实体细节支撑的世界观空讲
    - 连续密集的段子式吐槽导致叙事停滞

notes:
  extracted_blacklist:
    - 卡特琳娜
    - 百合号
    - 新奇
    - 奇普
    - 爆谢
    - 殷城
    - 莫瑞秀
    - 古科星
    - 墨星港
    - 太空潮汐
    - GASGHC
    - 伊坦
  setting_skeleton_summary: >
    高速成名的女性海盗在科幻银河背景中接下高价委托；故事通过飞船日常、娱乐垃圾信息、
    冒险家协会业务流程、路线排程和当场挑衅来推进主要冲突。
