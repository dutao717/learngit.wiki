# API文档
---
感谢您使用量化交易平台，以下内容主要介绍量化交易平台的API使用方法。

内容较多，可使用 `Ctrl+F` 进行搜索。

# 目录
---

   * [API文档](#api文档)
   * [目录](#目录)
   * [入门操作手册](#入门操作手册)
      * [基础知识](#基础知识)
      * [第一个策略](#第一个策略)
      * [通过history获得历史数据](#通过history获得历史数据)
         * [实用策略：双均线策略](#实用策略双均线策略)
   * [用户要实现的函数](#用户要实现的函数)
      * [initialize](#initialize)
      * [handle_data](#handle_data)
   * [回测引擎介绍](#回测引擎介绍)
      * [回测环境](#回测环境)
      * [数据](#数据)
      * [运行频率](#运行频率)
      * [订单处理(回测)](#订单处理回测)
      * [拆分合并和分红](#拆分合并和分红)
   * [API介绍](#api介绍)
      * [注意事项](#注意事项)
      * [策略设置函数](#策略设置函数)
         * [set_benchmark - 设置基准](#set_benchmark---设置基准)
      * [获取数据函数](#获取数据函数)
         * [Data_API.get_price - 获取历史数据](#data_apiget_price---获取历史数据)
         * [history - 回测中获取历史数据](#history---回测中获取历史数据)
         * [current - 回测中获取当前数据](#current---回测中获取当前数据)
         * [get_index_stocks - 获得指数成分股](#get_index_stocks---获得指数成分股)
         * [get_index_weights - 获得指数成分股](#get_index_weights---获得指数成分股)
      * [下单函数](#下单函数)
         * [order - 按股数下单](#order---按股数下单)
         * [order_target - 目标股数下单](#order_target---目标股数下单)
         * [order_value - 按价值下单](#order_value---按价值下单)
         * [order_target_value - 目标价值下单](#order_target_value---目标价值下单)
         * [order_percent - 按仓位下单](#order_percent---按仓位下单)
         * [order_target_percent - 目标仓位下单](#order_target_percent---目标仓位下单)
      * [其他函数](#其他函数)
         * [symbol - 获得指定代码的股票对象](#symbol---获得指定代码的股票对象)
         * [symbols - 获得指定代码的股票对象列表](#symbols---获得指定代码的股票对象列表)
   * [Python库](#python库)
      * [标准库](#标准库)
      * [第三方库](#第三方库)




# 入门操作手册
---
## 基础知识

每个策略程序需要定义两个函数：

- `initialize(context)`
- `handle_data(context, data)`

在策略回测开始前，回测引擎调用 `initialize()` 函数并传入参数 `context` 。该参数将在整个回测过程中保存和持续更新所需的全局变量，以供策略回测程序在每次迭代中进行访问。

当策略回测初始化以后，回测引擎在每次发生事件时调用函数 `handle_data()` 以执行策略逻辑。在每次调用中，变量 `context` 及以及变量 `data` 将被传入该函数。其中 `data` 代表‘事件’，包含样本池中的所有股票的当前一根 K 线信息（开盘价、最高价、最低价和收盘价）以及成交量。

## 第一个策略
以一个非常简单的策略程序为例：

```python
def initialize(context):
    pass

def handle_data(context, data):
    order(symbol('000001.SZ'), 100)
```

在此例中，我们用到了函数 `order()` ，其包含两个参数：资产对象和数量（如果为负值， `order()` 会执行卖出或者卖空操作）。此处我们将会在每次迭代时买入100股“平安银行”公司股票。

上述策略运行时，先调用 `initialize()` 函数，随后通过 `handle_data()` 逐日读取股票历史价格数据。每次调用 `handle_data()` 后，程序将会下单买入100股“平安银行”公司股票。调用完 `order()` 以后，委托单中的股票和数量信息将会录入。当 `handle_data()` 函数结束时，程序将会查看未成交委托单并尝试促使其成交。如果成交量足够多，委托单将会在扣除手续费和滑点后成交，因此买入成本将会超过100股“平安银行”公司股票价格。

## 通过history获得历史数据

### 实用策略：双均线策略

双均线策略是经典动量策略，虽然简单但很有指导性。其基本思想是计算两条移动均线，分别捕捉长期趋势和短期趋势。当短期移动均线上穿长期移动均线时，我们认为价格具有上涨动量并买入；当短期移动均线下穿长期移动均线时，则显示出下跌趋势，进而卖出。

该策略需要获得历史股票数据，因此要用到一个新的函数：`data.history()`。通过该函数可在回测过程中不断获得滚动窗口的数据。第一个参数表示滚动窗口长度，即所需K线的数量；第二个参数表示K线的类型（ `1d` ：日线， `1m` ：分钟线（暂不支持））。具体用法请见下例：

```python
def initialize(context):
    context.asset = symbol('000001.SZ')
    context.i = 0
def handle_data(context, data):
    # 前100个交易日作为指标计算的数据准备窗口，跳过。
    context.i += 1
    if context.i < 100:
        return
    # 计算均值
    # data.history() 接收相关参数并返回dataframe。
    short_mavg = data.history(context.asset, 'price', bar_count=50, frequency='1d').mean()
    long_mavg = data.history(context.asset, 'price', bar_count=100, frequency='1d').mean()
    # 策略逻辑
    if short_mavg > long_mavg:
        # order_target函数实现交易股票使之到指定股数功能。
        order_target(context.asset, 100)
    elif short_mavg < long_mavg:
        order_target(context.asset, 0)
symbols_default = ['000001.SZ']
```

`history()` 函数在策略构建中具有重要作用，因为绝大多数策略都需要以各种方式使用主要市场的历史行情。基于历史数据可以训练模型用以预测市场未来的走势。

此例中还调用了 `order_target()` 函数。此类order函数大大简化了委托管理和调仓过程。

# 用户要实现的函数

## initialize

    initialize(context)

初始化方法，在回测过程的开始阶段执行一次，用于初始化全局变量。

**参数**

- context: Context 对象，存放有当前的账户/股票持仓信息。

**返回**

- None

**示例**

```python
def initialize(context):
    # context为全局变量
    context.asset = symbol('000001.SZ')
```

## handle_data

    handle_data(context, data)
    
该函数每个单位时间会调用一次，如果按天回测，则每天调用一次，如果按分钟，则每分钟调用一次。

**该函数依据的时间是股票的交易时间，即 9:30 - 15:00。**

该函数在回测中的非交易日是不会触发的（如回测结束日期为2016年1月5日，则程序在2016年1月1日-3日时， `handle_data` 不会运行，4日继续运行）。

**参数** 

- context: `Context` 对象，存放有当前的账户/标的持仓信息。
- data: `BarData` 对象，可用来访问最近交易日的行情数据以及历史窗口数据。

**返回**

- None

**示例**

```python
def handle_data(context, data):
    order(symbol('000001.SZ'),100)
```

# 回测引擎介绍
---
## 回测环境

1. 回测引擎运行在 `Python3.x` 之上，请您的策略也兼容 `Python3.x` 。
2. 我们支持所有的 Python 标准库和部分常用第三方库。 

## 数据

1. 股票数据：我们拥有所有A股上市公司1990年以来的股票行情数据，为了避免幸存者偏差，我们包括了已经退市的股票数据。
2. 所有的行情数据我们均已处理好后复权信息。
3. 我们当日的回测数据会在收盘后通过多数据源进行校验，并在T+1（第二天）的00:01更新。

## 运行频率

1. **Bar的概念**

    在一定时间段内的时间序列就构成了一根 K 线（日本蜡烛图），单根 K 线被称为 Bar。
    
    如果是一分钟内的 Tick 序列，即构成一根分钟 K 线，又称分钟 Bar; 
    如果是一天内的分钟序列，即构成一根日线 K 线，又称日线 Bar。
    
    Bar 的示意图如下所示：
    
    ![Bar示意图](http://img0.ph.126.net/QVCQxL-2IUy6NYG9MD-oRQ==/6631975962305988684.png)
    
    Bar 就是时间维度上，价格在空间维度上变化构成的数据单元。如下图所示，多个数据单元 Bar 构成的一个时间序列。
    
    ![K线序列(Bar序列)](http://img1.ph.126.net/HAVUVlSog-bkwxWOm5UJWw==/6632518021535809699.png)

2. **频率详解**

    下列图片中齿轮为 `handle_data(context, data)` 的运行时间。
    
    频率：天
    
    当选择天频率时，算法在每根日线 Bar 都会运行一次，即每天运行一次。
    
    在算法中，可以获取任何粒度的数据。
    
    ![日K线(Bar序列)](http://img1.ph.126.net/bBL80Rm3WkBCYZ331cQ-tA==/6632136491003641585.png)


## 订单处理(回测)

对于您在某个单位时间下的单, 我们会做如下处理：

- 市价单：
    - 按天回测
        - 当 “最新价+滑点” 在涨跌停范围内，则进行撮合，反之撤销。
        - 交易价格：最新价 + 滑点，如果在开盘时刻运行， 最新价格为开盘价。 其他情况下， 为上一分钟的最后一个价格。
        - 注意：
            - `data` 是昨天的按天数据, 并非当天开盘价。
- 限价单
    - 按天回测：
        - 当 委托价 > 最新价 + 滑点，按市价单模式撮合。
        - 当 委托价 <= 最新价 + 滑点，则挂单，在Bar结束时按照Bar信息进行撮合： 
            - 当 委托价 > Bar 的最低价，则成交价为委托价
- 上述过程中，如果实际价格已经涨停或者跌停，则相对应的买单或卖单不成交，市价单直接取消，限价单会挂单直到可以成交。
- 一天结束后, 所有未完成的订单会被取消。
- 每次订单完成(完全成交)或者取消后，我们会根据成交量计算手续费，减少您的现金。
- 更多细节，请看 `order` 函数。

## 拆分合并和分红

当股票发生拆分，合并或者分红时，股票价格会受到影响，为了保证价格的连续性，我们使用后复权来处理之前的股票价格，给您的所有股票价格已经是后复权的价格。

# API介绍
---

## 注意事项

- 所有价格单位是元。
- 时间表示: 
    - 所有时间都是北京时间，时区：UTC+8。
    - 所有时间都是 `datetime.datetime` 对象。
- 每日结束时自动撤销所有未完成订单。
- 没有python基础的用户请注意，有的函数的定义中，某些参数是有值的，这个值是参数的默认值，这个参数是可选的，可以不传。
- 回测中，每日下单的最大数量为10000笔。

## 策略设置函数

### set_benchmark - 设置基准

    set_benchmark(benchmark)
    
默认我们选定了沪深300指数的每日价格作为判断您策略好坏和一系列风险值计算的基准。您也可以使用 `set_benchmark` 指定其他股票/指数/ETF的价格作为基准。注意：这个函数只能在 `initialize` 中调用。
    
**参数**

- benchmark: 用作基准的股票/指数/ETF

**返回**

None

**示例**

    set_benchmark(symbol('000300.SH'))


## 获取数据函数

### Data_API.get_price - 获取历史数据

    Data_API.get_price(security, start_date=None, end_date=None, frequency='daily', fields=None, skip_paused=False, fq='post', count=None)
    
获取一支或者多只股票的行情数据，按天或者按分钟，这里在使用时注意 `end_date` 的设置，不要引入未来的数据。

**注意**：在‘策略研究’模块中使用此函数需先执行：from CICC_DATA_API import Data_API。

**参数**

- security: 一只股票代码字符串形式或者一个股票代码的list。
- count: 与 **start_date 二选一，不可同时使用**。数量，返回的结果集的行数，即表示获取 end_date 之前几个 frequency 的数据。
- start_date: **与 count 二选一，不可同时使用**。字符串格式如'20150101'或者 `datetime.datetime` 对象，表示开始日期，如果 count 和 start_date 参数都没有，**会报错提示参数数量不足**。
- end_date: 格式同上，默认没有输入时表示当前日期，输出结果包含此日期。
- frequency: 单位时间长度，几天或者几分钟，现在支持 `'daily'` (等同于 `'1d'` )，默认值是 `'daily'` 。
- fields: 字符串 list，选择要获取的行情数据字段，默认是 None ，分两种情况：
    - 当参数 fq='none' 时，表示 ['trade_date', 'open_price', 'close_price', 'high_price', 'low_price', 'trade_vol', 'trade_amount', 'weight_price', 'mkt_val'] 这几个标准字段。
    - 当参数 fq='post' 时，表示 ['trade_date', 'rr_last_price', 'rr_open_price', 'rr_high_price', 'rr_low_price', 'rr_close_price', 'rr_factor', 'trade_amount', 'trade_vol']。
- skip_paused: 是否跳过不交易日期(包括停牌，未上市或者退市后的日期)。
    - True: 当只选取一只股票，停牌日期对应的价格跳过；当选取多只股票时，为统一时间轴，停牌日期价格数据填充为nan。
    - False: 停牌时会使用停牌前的数据填充，默认值为False。
- fq: 复权选项:
    - 'none': 不复权, 返回实际价格。
    - 'post': 后复权，默认值为后复权选项。


**返回**

- **请注意, 为了方便比较一只股票的多个属性，同时也满足对比多只股票的一个属性的需求，我们在 security 参数是一只股票和多只股票时返回的结构完全不一样。**

- 如果是一只股票，且为 string 形式('600000.SH')则返回 `pandas.DataFrame` 对象， 行索引是日期，列索引是行情字段名字，如 'open_price'/'close_price' 。比如： `Data_API.get_price('600000.SH', '20150105', '20150106', fields=['open_price', 'close_price', 'high_price', 'low_price', 'trade_vol', 'trade_amount'], fq='none')` 返回：

    |.|open_price	|close_price	|high_price	|low_price	|trade_vol	|trade_amount|
    |---|---|---|---|---|---|
    |20150105 |15.88	|16.07	|16.25	|15.56	|513568709	|8182820911 |
    |20150106 |16.00	|16.13	|16.68	|15.82	|511684535	|8311084820 |

- 如果是输入 security 是 list 格式（包含一只股票或多只股票），则返回 `pandas.Panel` 对象，其中包含数个 `pandas.DataFrame` 对象，索引是行情字段(open_price/close_price/…)，每个 `pandas.DataFrame` 的行索引是股票代号，列索引是日期。比如`Data_API.get_price(['600000.SH', '300145.SZ'], '20150105', '20150106')['open_price']`返回：

    |.|20150105	|20150106 |
    |---|---|---|
    |300145.SZ	|21.47	|21.48|
    |600000.SH	|15.88	|16.00|

**示例**

```python
# 获取一只股票

# 获得000001.SH的2015年01月的数据, 只获取open_price + close_price字段
df = Data_API.get_price('600000.SH', start_date='20150101', end_date='20150131', frequency='daily', fields=['open_price', 'close_price'], fq='none') 
# 获取获得600000.SH在2015年01月31日前2个交易日的数据
df = Data_API.get_price('600000.SH', count=2, end_date='20150131', fields=['open_price', 'close_price'], fq='none') 
# 获取获得600000.SH在2015年01月31日前2个交易日的数据，只获取rr_open_price + rr_close_price字段即后复权价格
df = Data_API.get_price('600000.SH', count=2, end_date='20150131', fields=['rr_open_price', 'rr_close_price'], fq='post')  
# 获得000001.SH的2015年12月1号到2015年12月2日的数据
df = Data_API.get_price('000001.SH', start_date='20151201', end_date='20151202') 
```
```python
# 获取多只股票

# 获取的两只股票的2015年的天数据，返回一个pandas.Panel。
panel = Data_API.get_price(['000001.SZ', '000002.SZ'], start_date='20150101', end_date='20151231', fq='none') 
# 获取开盘价的pandas.DataFrame，行索引是股票代号，列索引是日期。
df_open = panel['open_price']
# 获取交易量的pandas.DataFrame
df_volume = panel['trade_vol']  
```

### history - 回测中获取历史数据

    history(self, assets, fields, bar_count, frequency)

在回测过程中获得历史行情数据。

**关于停牌**：因为获取了多只股票的数据，可能有的股票停牌有的没有，为了保持时间轴的一致，我们默认没有跳过停牌的日期，停牌时使用停牌前的数据填充。

**当取天数据时，不包括当天的，即使是在收盘后**

**参数**

- assets: 资产对象或者资产对象列表。
- fields: 指标名称或者指标名称列表。可选指标名称包含：open，high，low，close，volume，price，last_traded。
- bar_count: 数量，返回的结果集的行数。
- frequency: '1d' 表示日线数据。


**返回**

`pandas.Series` 或 `pandas.DataFrame` 或 `pandas.Panel` ，返回值取决于传入的 assets 和 fields 的数量。

- 单个 asset 和单个 field ：返回 `pandas.Seires`， index 为时间
- 多个 assets 和单个 field ：返回 `pandas.DataFrame` ，index为时间，columns为assets
- 单个 asset 和多个 fields ：返回 `pandas.DataFrame` ，index为时间，columns为fields
- 多个 assets 和多个 fields ：返回 `pandas.Panel` ，index为fields，major axis为时间，minor axis为assets。

**示例**

```python
def initialize(context):
    context.assets = [symbol('000001.SZ'), symbol('000002.SZ')]
def handle_data(data, context):
    # 000001(平安银行)和000002（万科A）过去5天的每天的开盘价，一个pd.DataFrame对象，index是datatime，columns是资产对象。
    h = data.history(context.assets, 'open', 5, '1d')
    # 000001(平安银行)过去5天的收盘价平均值。
    h_avg = data.history(symbol('000001.SZ'), 'close', 5, '1d').mean()

```

### current - 回测中获取当前数据

    current(self, assets, fields)

在回测过程中获得当前K线数据。

**参数**

- assets: 资产对象或者资产对象列表。
- fields: 指标名称或者指标名称列表。可选指标名称包含：open，high，low，close，volume，price，last_traded。

**返回**

`pandas.Series` 或 `pandas.DataFrame`，返回值取决于传入的 assets 和 fields 的数量。

- 单个 asset 和单个 field ：返回单个值
- 多个 assets 和单个 field ：返回 `pandas.Series` ，index 为 assets
- 单个 asset 和多个 fields ：返回 `pandas.Series` ，index 为 fields
- 多个 assets 和多个 fields ：返回 `pandas.DataFrame` ，index 为 assets ， columns 为 fields。

**示例**

```python
def initialize(context):
    context.assets = [symbol('000001.SZ'), symbol('000002.SZ')]
def handle_data(data, context):
    # 000001(平安银行)和000002（万科A）当天开盘价和最近交易日期，一个pd.DataFrame对象，index是资产对象，columns是fields。
    h = data.current(context.assets, ['open', 'last_traded'])

```

### get_index_stocks - 获得指数成分股

    get_index_stocks(index_symbol, date=None)

获取一个指数给定日期在平台可交易的成分股列表，我们支持多种股票指数成分股数据。为了避免未来函数，我们支持获取历史任意时刻的指数成分股信息。

**参数**

- index_symbol: 指数代码。
- date: 查询日期，一个字符串(格式类似'20151015')，或者datetime.datetime对象。当参数为None时，默认使用今天。

**返回**

返回股票代码的`list`

**示例**

```python
# 获取所有沪深300指数成分股
stocks = get_index_stocks('000300', date='20151015')
```

### get_index_weights - 获得指数成分股

    get_index_weights(index_symbol, date=None)

获取某一指数在某一时刻的成分股权重。我们支持多种股票指数成分权重数据。为了避免未来函数，我们支持获取历史任意时刻的指数成分权重信息。

**参数**

- index_symbol: 指数代码。
- date: 查询日期，一个字符串(格式类似'20151015')，或者datetime.datetime对象。当参数为None时，默认使用今天。

**返回**

每只股票在指数中的构成权重信息表`pandas.DataFrame`。

**示例**

```python
# 获取上证50指数在2016年8月1日的指数权重
weights = get_index_weights('000016','20160801')
```

返回结果如下：

|.|con_code|weight|
|---|---|---|
|0 |600000.SH|3.750|
|1 |600010.SH|0.761|
|...|...|...|
|49|601998.SH|0.507|
    
## 下单函数

**提示：所有下单函数可以在 handle_data中使用。**

### order - 按股数下单

    order(asset, amount, limit_price=None)

**参数**

- asset: 资产对象， 如 `symbol('000001.SZ')` 。
- amount: 交易数量，正数表示买入，负数表示卖出。
- limit_price: 限价单的限制价格，默认为 None ，表示市价单。

**返回** 

order_id 或者 None，如果创建订单成功，则返回 order_id 对象，失败则返回 None。

**示例**

```python
# 买入平安银行股票100股
order(symbol('000001.SZ'), 100) # 下一个市价单
order(symbol('000001.SZ'), 100, limit_price=10) # 以10块价格下一个限价单
```

可能的失败原因:

1. 股票数量经调整后变成0 (请看下面的说明)
2. 股票停牌
3. 股票未上市或者退市
4. 股票不存在
5. 为股票、基金开了空单
对于原因4，我们会抛出异常停止运行，因为我们认为这是您代码的bug。

**注意:**

- 因为下列原因，有时候实际买入或者卖出的股票数量跟您设置的不一样，这个时候我们会在您的log中添加警告信息。

1. 买入时会根据您当前的现金来限制您买入的数量。
2. 卖出时会根据您持有股票的数量来限制您卖出的数量。
3. 我们会遵守A股交易规则：每次交易数量只能是100的整数倍，但是卖光所有股票时不受这个限制。

- 根据交易所规则，每天结束时会取消所有未完成交易。

### order_target - 目标股数下单

    order_target(asset, target, limit_price=None)


**参数**

- asset: 资产对象， 如 `symbol('000001.SZ')`。
- target: 交易数量，正数表示买入，负数表示卖出。
- limit_price: 限价单的限制价格，默认为 None，表示市价单。

**返回** 

order_id 或者 None，如果创建订单成功，则返回 order_id 对象，失败则返回None。

**示例**

```python
# 卖出平安银行所有股票
order_target(symbol('000001.SZ'), 0)
# 买入平安银行所有股票到100股
order_target(symbol('000001.SZ'), 100)
```

### order_value - 按价值下单

    order_value(asset, value, limit_price=None)

买卖价值为 value 的股票，**金融期货暂不支持该API**

**参数**

- asset: 资产对象， 如 `symbol('000001.SZ')`。
- value: 资产价值。
- limit_price: 限价单的限制价格，默认为 None，表示市价单。

**返回** 

order_id 或者 None，如果创建订单成功，则返回 order_id 对象，失败则返回 None。

**示例**

```python
# 卖出价值为10000元的平安银行股票
order_value(symbol('000001.SZ'), -10000)
# 买入价值为10000元的平安银行股票
order_value(symbol('000001.SZ'), 10000)
```

### order_target_value - 目标价值下单

    order_target_value(asset, target, limit_price=None)
    
调整股票仓位到 target 价值，**金融期货暂不支持该API**

**参数**

- asset: 资产对象， 如 `symbol('000001.SZ')`。
- target: 期望的资产最终价值。
- limit_price: 限价单的限制价格，默认为 None，表示市价单。

**返回**
order_id 或者 None，如果创建订单成功，则返回 order_id 对象，失败则返回 None。

**示例**

```python
# 卖出平安银行所有股票
order_target_value(symbol('000001.SZ'), 0)
# 调整平安银行股票仓位到10000元价值
order_target_value(symbol('000001.SZ'), 10000)
```

### order_percent - 按仓位下单

    order_percent(asset, percent, limit_price=None)

买卖价值占账户总价值比例为 percent 的股票，**金融期货暂不支持该API**

**参数**

- asset: 资产对象， 如 ·symbol('000001.SZ')·。
- percent: 资产所占账户总价值的比例，例如，0.5表示50%。
- limit_price: 限价单的限制价格，默认为 None，表示市价单。

**返回**
order_id 或者 None，如果创建订单成功，则返回 order_id 对象，失败则返回 None。

**示例**

```python
# 卖出价值占账户总价值比例为50%的平安银行股票
order_percent(symbol('000001.SZ'), -0.5)
# 买入价值占账户总价值比例为50%的平安银行股票
order_percent(symbol('000001.SZ'), 0.5)
```

### order_target_percent - 目标仓位下单

    order_target_percent(asset, target, limit_price=None)
    
调整股票仓位到 percent，**金融期货暂不支持该API**

**参数**

- asset: 资产对象， `如symbol('000001.SZ')`。
- percent: 期望的最终仓位，例如，0.5表示50%
- limit_price: 限价单的限制价格，默认为 None，表示市价单。

**返回**
order_id 或者 None，如果创建订单成功，则返回 order_id 对象，失败则返回 None。

**示例**

```python
# 卖出平安银行所有股票
order_target_percent(symbol('000001.SZ'), 0)
# 调整平安银行股票仓位到账户总价值的50%
order_target_percent(symbol('000001.SZ'), 0.5)
```

## 其他函数

### symbol - 获得指定代码的股票对象

    symbol(symbol_str)

返回指定代码的股票对象(Equity)，可用于传入需要资产类型参数的 API，如 order 、 history 函数等。

**参数**

- symbol_str: 股票代码，如'000001.SZ'。


**返回**
股票对象(Equity)。

**示例**

```python
# 获得'000001.SZ'的股票对象，并传入order函数。
order(symbol('000001.SZ'), 100) 
```

### symbols - 获得指定代码的股票对象列表

    symbols(*args)

返回多个代码的股票对象构成的列表。

**参数**

- *args: 多个股票代码。


**返回**
股票对象构成的列表。

**示例**

```python
def initialize(context):
    # 获得 000001(平安银行)和000002（万科A）股票对象构成的列表
    context.assets = symbols('000001.SZ', '000002.SZ')
def handle_data(data, context):
    # 000001(平安银行)和000002（万科A）当天开盘价和最近交易日期，一个pd.DataFrame对象，index是资产对象，columns是fields。
    h = data.current(context.assets, ['open', 'last_traded'])
```

# Python库
---

## 标准库

我们支持所有 Python 标准库(https://docs.python.org/2/library/index.html)，您可以通过 `import` 的方式进行引入。


## 第三方库

我们支持以下Python第三方库，您可以通过import的方式进行引入: 
在研究模拟中, 您可以运行 !pip list 来查看所有安装的第三库和版本。

回测模块：

**beautifulsoup4, numpy, pandas, pycrypto, requests, scipy, seaborn, sklearn, statsmodels, xlrd**


研究模块：

**beautifulsoup4, matplotlib, numpy, openpyxl, pandas, pillow, pymc, pycrypto, scipy, seaborn, sklearn, statsmodels, tables, requests, xlrd, xlwt, zipline**
