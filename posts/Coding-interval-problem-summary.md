# 算法题总结:区间问题

## 经典问题 1:LeetCode 56

Given an array of intervals where intervals[i] = [starti, endi], merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

**Example 1:**

```
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

Explanation: Since intervals [1,3] and [2,6] overlap, merge them into [1,6].

### 思路

原二维数组按照开始时间排序,然后遍历所有的区间,如果和前区间有交集,和前区间合并,修改结束时间;如果开始时间大于前区间的结束时间,作为单独的区间添加到结果中。

### 代码

```java
public int[][] merge(int[][] intervals) {
    //输入检查
    if (intervals == null || intervals.length == 0) {
        return null;
    }
    List<int[]> result = new ArrayList<>();
    //按照开始时间排序
    Arrays.sort(intervals, (a,b)-> {
        if (a[0] == b[0]) {
            return Integer.compare(a[1], b[1]);
        }
        return Integer.compare(a[0], b[0]);
    });
    //遍历
    for (int[] interval : intervals) {
        if (result.size() == 0) {
            result.add(interval);
            continue;
        }
        //result is not null
        int[] tail = result.get(result.size() -1);
        //no overlap
        if (interval[0] > tail[1]) {
            result.add(interval);
        }
        //overlapped
        else if(interval[0] <= tail[1]) {
            tail[1] = Math.max(interval[1], tail[1]);  //注意interval 可能完全被包含在tail 中,所以这里需要用Math.max()
        }
    }
    return result.toArray(new int[0][]); // java 技巧 List<int[]> --> int[][] 使用 result.toArray(new int[0][]),需要记忆
}
```

**一句话描述:** 按照开始时间排序,然后扫描并合并区间

---

## 经典问题 2:LeetCode 435. Non-overlapping Intervals

Given an array of intervals intervals where intervals[i] = [starti, endi], return the minimum number of intervals you need to remove to make the rest of the intervals non-overlapping

### 思路

贪心,按照结束时间排序,结束时间早的排在前面,这样给后面的区间留出更多的空间。然后扫描所有区间,看哪些可以保留,计数可以保留的区间个数,最后返回总区间 - 可以保留的区间个数。

这里的 minimum 在开始排序时通过贪心保证。

### 代码

```java
public int eraseOverlapIntervals(int[][] intervals) {
    if (intervals.length == 0) return 0;

    // 按结束时间升序排序(用 Integer.compare 避免减法溢出)
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[1], b[1]));

    int kept = 1;                 // 第一个区间(结束最早)一定保留
    int lastEnd = intervals[0][1];

    for (int i = 1; i < intervals.length; i++) {
        // 开始时间不早于上一个保留区间的结束时间,则不重叠([1,2] 与 [2,3] 不算重叠)
        if (intervals[i][0] >= lastEnd) {
            kept++;
            lastEnd = intervals[i][1];
        }
        // 否则与已保留的区间重叠,直接丢弃(即移除它)
    }

    // 移除数 = 总数 - 最多保留数
    return intervals.length - kept;
}
```

**一句话描述:** 贪心,按照结束时间排序,给后面留出更多的空间,容纳更多的区间

---

## 经典问题 3:LeetCode 253 — Meeting Rooms II

Given an array of meeting time intervals intervals where intervals[i] = [start_i, end_i], return the minimum number of conference rooms required.

**Example 1:**

```
Input: intervals = [[0,30],[5,10],[15,20]]
Output: 2
```

### 思路

使用最小堆,使用堆的 size 记录房间的数量,成员是会议的结束时间,堆顶是最早结束的会议的时间。先按照开始时间排序,然后扫描:如果本次会议的开始时间大于等于之前最早结束的会议时间,就把之前的时间出堆,然后本次会议的结束时间入堆,相当于重用了之前的会议室;如果最早结束的会议时间还是比目前会议的开始时间晚,说明所有的会议室都被占用,需要直接新开会议室。堆的 size 是持平或者增加的,所以最后的结果就是最大的会议室数量,不需要维护一个最大的会议室数量的值。

### 代码

```java
public int minMeetingRooms(int[][] intervals) {
    if (intervals.length == 0) return 0;

    // 按开始时间升序排序
    Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

    // 堆里存放"正在使用中的会议室"的结束时间,堆顶是最早结束的
    PriorityQueue<Integer> heap = new PriorityQueue<>();

    for (int[] meeting : intervals) {
        // 最早结束的会议已经结束,复用它的会议室
        if (!heap.isEmpty() && heap.peek() <= meeting[0]) {
            heap.poll();
        }
        // 当前会议占用一个会议室(新开的或复用的)
        heap.offer(meeting[1]);
    }

    // 堆的大小就是同时使用的会议室数量
    return heap.size();
}
```

**一句话描述:** 按照开始时间排序,最小堆模拟会议预定系统,这个方案最接近于业务的本质,易理解

---

## 经典问题 4:LeetCode 1235 Maximum Profit in Job Scheduling

We have n jobs, where every job is scheduled to be done from startTime[i] to endTime[i], obtaining a profit of profit[i].

You're given the startTime, endTime and profit arrays, return the maximum profit you can take such that there are no two jobs in the subset with overlapping time range.

If you choose a job that ends at time X you will be able to start another job that starts at time X.

```
Input: startTime = [1,2,3,3], endTime = [3,4,5,6], profit = [50,10,40,70]
Output: 120
```

Explanation: The subset chosen is the first and fourth job. Time range [1-3]+[3-6], we get profit of 120 = 50 + 70.

### 思路

整体使用 DP:`dp[i] = Math.max(dp[i-1], w[i] + dp[p])`,p 是最后一个不和当前任务冲突的任务,使用二分法选 p,所以先用结束时间升序排列,保证当前的任务和前驱任务不冲突。

### 代码

```java
// 带权区间调度:按结束时间排序 + DP + 二分找前驱
static int maxProfit(int[] start, int[] end, int[] w) {
    int n = start.length;
    Integer[] idx = new Integer[n];
    for (int i = 0; i < n; i++) idx[i] = i;
    // 按结束时间升序
    Arrays.sort(idx, (a, b) -> Integer.compare(end[a], end[b]));

    int[] ends = new int[n]; // 排序后的结束时间,供二分使用
    for (int i = 0; i < n; i++) ends[i] = end[idx[i]];

    int[] dp = new int[n + 1]; // dp[i]:前 i 个任务的最大收益
    for (int i = 1; i <= n; i++) {
        int cur = idx[i - 1];
        // 找最后一个 end <= start[cur] 的任务,返回其个数 p
        int lo = 0, hi = i - 1;
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (ends[mid] <= start[cur]) lo = mid + 1;
            else hi = mid;
        }
        int p = lo; // 前 p 个任务都与当前任务不冲突
        // 不选当前任务 vs 选当前任务
        dp[i] = Math.max(dp[i - 1], w[cur] + dp[p]);
    }
    return dp[n];
}
```

**一句话总结:** dp,使用二分查找前驱,p 代表前 p 个任务和当前任务不冲突,通过二分找到的这个 p

---

## 经典问题 5:729. My Calendar I

You are implementing a program to use as your calendar. We can add a new event if adding the event will not cause a double booking.

A double booking happens when two events have some non-empty intersection (i.e., some moment is common to both events.).

**Example 1:**

```
Input
["MyCalendar", "book", "book", "book"]
[[], [10, 20], [15, 25], [20, 30]]
Output
[null, true, false, true]
```

### 思路

使用 treemap 维护已经接受的区间,新区间到来后只需要和本区间前后的区间对比就可以了,然后确定是否可以有空间插入。

### 代码

```java
// 729 会议室 I:不允许任何重叠,新区间 [s, e) 只和相邻两个区间比较
class MyCalendar {
    private static TreeMap<Integer, Integer> map = new TreeMap<>();
    public boolean book(int s, int e) {
        // 左邻居:开始时间 <= s 的最大区间,若它的结束时间 > s 则重叠

        //用开始时间寻找离自己最近的前一个会议,map.floorEntry(key)
        Map.Entry<Integer, Integer> left = map.floorEntry(s);
        //如果这个会议的结束时间比本次的开始时间大,无法安排
        if (left != null && left.getValue() > s) return false;
        // 右邻居:开始时间 >= s 的最小区间,若它的开始时间 < e 则重叠
        Map.Entry<Integer, Integer> right = map.ceilingEntry(s);
        //如果右侧的开始时间小于我们的结束时间,无法安排
        if (right != null && right.getKey() < e) return false;

        //剩余的情况可安排
        map.put(s, e);
        return true;
    }
}
```

**一句话:** treemap 天然的按照开始时间排序,这个题目的会议室只有一间

---

## 729 基础上追问:会议室有 k 个

下面以 3 个会议室为例,需要使用差分算法:每次假设开始时间 +1,结束时间 -1,然后按照时间顺序模拟一遍,算在整个生命周期净值是否 >= 3,是则回滚返回 false。

```java
// 731 日程安排 II:不允许三重预订
class MyCalendarTwo {
    private final TreeMap<Integer, Integer> diff = new TreeMap<>();

    public boolean book(int start, int end) {
        // 1. 先"假装"接受:登记两个事件
        diff.merge(start, 1, Integer::sum);   // start 处 +1, start, end 都是时间,如果重叠的时间直接 value 相加
        diff.merge(end, -1, Integer::sum);    // end 处 -1

        // 2. 按时间从小到大累加,看人数有没有到 3
        int cur = 0;
        for (int v : diff.values()) {         // values() 已按时间升序, treemap 特性保证了
            cur += v;
            if (cur >= 3) {
                // 3. 超限:把刚才的两次修改撤销,返回 false
                diff.merge(start, -1, Integer::sum);
                diff.merge(end, 1, Integer::sum);
                return false;
            }
        }
        return true;                          // 没超限,保留修改
    }
}
```
