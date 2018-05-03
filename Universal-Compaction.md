# Universal Compaction的两个重点问题

## Universal Compaction中层与文件的组织和安排

### Universal Compaction的基本单位
Universal中compation的单位是sorted run; L0层每个table是一个sorted Run，非L0层整个一层是一个sorted run;实际上在Universal中，一个sorted run相当于Level Compaction中的一个table。

注意：options.level0_file_num_compaction_trigger、options.level0_slowdown_writes_trigger、options.level0_stop_writes_trigger 这三个参数描述的对象不再是L0 sst的个数，而是sorted run的个数。





## Universal Compaction的规则

### Universal Compaction的触发条件

以下几个条件的Precondition是:  sorted run 的个数 >= options.level0_file_num_compaction_trigger。


1、	条件1：通过空间放大率触发合并  不太好理解

2、	条件2：单个文件大小比例

3、	条件3：根据sorted sorts 的个数触发合并

（1）确保合并后 sorted run 的个数小于配置的options.level0_file_num_compaction_trigger + 1；

（2）如果需要合并的 sorted run 的个数大于 options.compaction_options_universal.max_merge_width， 我们将总数限制到 options.compaction_options_universal.max_merge_width。


如果不满足1、2，就会去判断是不是满足3；好像如果不满足1 就会去判断是不是满足2。

### 相关Options

options.compaction_options_universal.min_merge_width

options.compaction_options_universal.max_merge_width

options.compaction_options_universal.size_ratio

size_ratio_trigger = 1 + options.compaction_options_universal.size_ratio / 100

### Universal Compaction 输出文件的选择和存放规则

Universal Compaction选择相邻的几个sorted runs进行Compaction。相邻的几个sorted runs：Rm,…Rn合并后，生成新的Rn’会尽量放在最高（n尽可能大）的空层，如果Rn所在的层之后没有空层，则放在Rn所在的那一层。

整个过程中第一次compaction时，选择L0的一个或多个Sorted Run进行compaction，生成的sorted run会放在L6（最高层）。正因为是“整层合并” 和 “输出尽量放在高层”的特点，所以会出现L0和Ln之间有很多空的层。


正是由于如上的存放规则，保证了如下的排序原则。  应该有这样的因果关系，但是我好像没有理解，感觉矛盾。

### Universal Compaction中sorted run的排序原则 
假设我们有如下的 sorted runs：R1, R2, R3, ..., Rn。R1的数据最新更新的，Rn 的数据是最旧的。 sorted runs 是根据其中包含的数据的新旧排序的，而不是 sorted run 自己的更新时间。（sorted run自己的更新时间是指sorted run生成的时间。 包含的数据的新旧指数据输入的时间指所有Key的时间的并集，如果R由Rn和Rm合并而来，那么数据的时间取Rn和Rm的并集。）我们用[t1,t2]表示一个sorted run的数据新旧时间。 当用1 1 2 8表示4个sorted runs和它们的相对位置  每个数字代表一个sorted run，以及这个sorted run 的tables的数量。









#  与Level Compaction相比Universal Compaction的特点

相对于level compaction，Univeral compaction由于每一次合并的文件较多，相对于level compaction的多层合并，写放大较小，付出的代价是空间放大较大。


