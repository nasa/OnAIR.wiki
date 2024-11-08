
# **WIP: Under Construction and not yet complete.**

The cognitive architecture is the backbone of OnAIR.

- [Configuration Files](#the-configuration-files)
  - [Initialization File](#initialization-ini-file)
  - [Telemetry Definitions File](#telemetry-definitions-json-file)
- [OnAirDataSource](#the-onairdatasource)
- [Pipeline](#the-pipeline)
  - [Data Types](#data-types)
  - [Plugins](#the-plugins)

## The Configuration Files
These files define the components and data structure that will be used by a running instance of OnAIR.

### Initialization (.ini) File
Provides the details about the components and other files used by OnAIR to perform its data reasoning.

It consists of the following sections:

>#### **[FILES]** (Required)
>Pathing and file name information  
>|Key|Required?|Expected Type|Description|
>|-|-|-|-|
>|TelemetryFilePath|Yes|str|location of the telemetry file on the local system|
>|TelemetryFile|Yes|str|name of the telemtry file, used by file access [OnAir data sources](#the-onairdatasource)|
>|MetaFilePath|Yes|str|location of the telemtry definitions file|
>|MetaFile|Yes|str|name of the [telemetry definitions file](#telemetry-definitions-json-file), a JSON file|

>#### **[DATA_HANDLING]** (Required)
>The telemetry data parser
>|Key|Required?|Expected Type|Description|
>|-|-|-|-|
>|DataSourceFile|Yes|str|full path and python file name of the [OnAir data source](#the-onairdatasource) to use|

>#### **[PLUGINS]** (Required) 
>The various [plugins](#the-plugins) that OnAIR will use to construct the [pipeline](#the-pipeline)
>|Key|Required?|Expected Type|Description|
>|-|-|-|-|
>|KnowledgeRepPluginDict|Yes|dict|Knowledge Representation plugins to be used at runtime|
>|LearnersPluginDict|Yes|dict|Learner plugins to be used at runtime|
>|PlannersPluginDict|Yes|dict|Planner plugins to be used at runtime|
>|ComplexPluginDict|Yes|dict|Complex Reasoner plugins to be used at runtime|
>
>Each plugin dictionary item consists of the key, name for the plugin at runtime, to value, path to the plugin's base directory. Runtime plugin name is not required to be the same as the name of the plugin, but the directory used for the plugin must contain the concrete plugin class named **\<directory name\>_plugin.py**. Multiple of the same plugin directory may be used by defining unique key names, e.g. {"Reporter1":"plugins/reporter", "Reporter2":"plugins/reporter"} will provide two reporter plugins. A plugin type may be left empty by giving it an empty dict, **{}**.

>#### **[OPTIONS]** (Optional)
>Provides settings for runtime
>|Key|Required?|Expected Type|Description|
>|-|-|-|-|
>|IO_Enabled| No | bool | runtime text output or not, omission equates to **_false_**

### Telemetry (.json) File
Defined in the [initilization file](#initialization-ini-file) file as the 'Metafile.' Provides the information necessary for OnAIR to understand received data.

## The OnAirDataSource
This is the adapter that attaches OnAIR to a telemetry source. It provides the basic data that is used by the cognitive components to render reasoning about the system.

There are a few provided by default (located in the [onair/data_handling](https://github.com/nasa/OnAIR/tree/686df367bf4b9679ee9be11524230e99a499e5f0/onair/data_handling) directory):
- CSV - data from a .csv formatted file
- Redis - data from Redis server channels
- SBN - data via the Software Bus Network attached to an instance of [NASA's core Flight Software](https://github.com/nasa/cFS "cFS on GitHub")

However, all of these just implement the abstract class `OnAirDataSource` and users are able (nay, encouraged!) to write their own.

## The Pipeline
This is the path in which the received data from the source will flow.

The order of plugin operations is determined by placement in the plugin list within the [initilization](#initialization-ini-file) file used when running OnAIR. Plugins run from first to last in the order they are placed within their dictionary definitions.

Data received by the defined [OnAirDataSource](#the-onairdatasource) is fed into the pipeline in a by taking the currently received telemetry, referred to as the frame, which gets transferred to the pipeline into a Python list called the `low_level_data`. Each frame is like a cell in animation, with only the new data received layered on top of old data. Stagnant data is kept in the `low_level_data`, much like the background in an animated feature doesn't change; whereas current frame data overwrites any old data, like characters in the foreground moving about. The new data replaces old data, but unreceived telemetry values are retained. 

For instance:  
>Our data order of telemetry is [Time, Money, Effort]. Time will increment at every step, '-' means no data.
>
>| Step | data | frame | low_level_data | Notes |
>|-|-|-|-|-|
>|1| None | [0, '-', '-'] | [0, '-', '-'] | Only time is set |
>|2| Effort, 5 | [1, '-', 5] | [1, '-', 5] | Time overlain, Effort received |
>|3| Effort, 10 | [2, '-', 10] | [2, '-', 10] | Time and Effort overlain |
>|4| Money, 20 | [3, 20, '-'] | [3, 20, 10] | Time overlain, Money received, Effort retained |
>|5| Money, 40 | [4, 40, 0] | [4, 40, 0] | Time, Money and Effort overlain |
>| | Effort, 0 | | | |
>|6| None | [5, '-', '-'] | [5, 40, 0] | Time overlain, Money and Effort retained |


### Data Types
There are two types of data used by the constructs in OnAIR, low and high level data

- `low_level_data`
  - Python list of telemetry values
  - Updated with new telemetry value from the frame at each step of operation

- `high_level_data`
  - dict, each key is a plugin runtime name, its value the dict returned by `render_reasoning`
  - built and grows as the [pipeline](#the-pipeline) is traversed

### The Plugins

There are two methods required to be implemented by OnAIR for the plugins, `update` and `render_reasoning`.
- `update` pulls data into the plugin for use, this includes either `low_level_data`, `high_level_data`,` or both dependent upon the plugin type
- `render_reasoning` pushes out reasoned results data in a dict, i.e., this is the data you want made available to plugins further down the pipeline

What a plugin does with the data and how it renders its reasoning is up to the plugin developer to decide. However, the order of operations is established by the initialize file used and OnAIR.

### Plugin Flow

- Knowledge Representations (KR) - run first
  - all KRs run `update`, receiving ONLY `low_level_data`
  - all KRs run `render_reasoning`, returning their respective dictionaries of reasonings
  - all KR reasonings are put into the `high_level_data` as "\<KR plugin name\>:{\<returned reasoning dict\>}"
- Learners (LN) - run second
  - all KRs run `update`, receiving `low_level_data` and all KR's resonings in the `high_level_data`
  - LNs do not receive other LNs reasonings
  - all LNs run `render_resoning`, returning their respective dictionaries of reasonings
  - all LN resonings are put into the `high_level_data` as "\<LN plugin name\>:{\<returned reasoning dict\>}"
- Planners (PL) - run third
  - all PLs run `update`, receiving ONLY KR's and LN's reasonings in the `high_level_data`
  - PLs do not receive other PLs resonings
  - all PLs run `render_resoning`, returning their respective dictionaries of reasonings
  - all PL resonings are put into the `high_level_data` as "\<PL plugin name\>:{\<returned reasoning dict\>}"
- Complex Reasoners (CR) - run last
  - each CR runs `update` and `render_resoning` receiving all KR, LN, PL, and any previous CR's reasonings in the `high_level_data`
  - each CR completes resoning, returning their respective dictionaries of reasonings
  - each CR resonings are put into the `high_level_data` as "\<CR plugin name\>:{\<returned reasoning dict\>}"
  - CRs in turn get progressively more data than the one before it

Here is a illustration of this relationship:
[insert image here]


The best way to "see" this relationship is to run the reporter example:
```
python driver.py onair/config/reporter_config.ini
```
sample output:
```
...
INTERPRETED SYSTEM STATUS: ---
Knowledge Reporter 1: UPDATE
Knowledge Reporter 2: UPDATE
Knowledge Reporter 1: RENDER_REASONING
Knowledge Reporter 2: RENDER_REASONING
Learners Reporter 1: UPDATE
Learners Reporter 2: UPDATE
Learners Reporter 1: RENDER_REASONING
Learners Reporter 2: RENDER_REASONING
Planner Reporter 1: UPDATE
Planner Reporter 2: UPDATE
Planner Reporter 1: RENDER_REASONING
Planner Reporter 2: RENDER_REASONING
Complex Reporter 1: UPDATE
Complex Reporter 1: RENDER_REASONING
Complex Reporter 2: UPDATE
Complex Reporter 2: RENDER_REASONING
...
```

This gives some minimal output; however, you can edit the reporter plugin ([plugin/reporter/reporter_plugin.py](https://github.com/nasa/OnAIR/blob/686df367bf4b9679ee9be11524230e99a499e5f0/plugins/reporter/reporter_plugin.py) line 14) and change verbose_mode to True:

```
...
INTERPRETED SYSTEM STATUS: ---

Knowledge Reporter 1: UPDATE

 : headers ['Time', 'VOLTAGE', 'CURRENT', 'THRUST', 'ALTITUDE', 'ACCELERATION', 'TEMPERATURE', 'SCIENCE_COLLECTION', 'LABEL_ERROR_STATE']

 : low_level_data <class 'list'> = '[946707839.0, 30.0, 12.0, 200.0, 0.0, 0.0, 182.28, 0.0, 1.0]'

 : high_level_data <class 'dict'> = '{}'

Knowledge Reporter 2: UPDATE

 : headers ['Time', 'VOLTAGE', 'CURRENT', 'THRUST', 'ALTITUDE', 'ACCELERATION', 'TEMPERATURE', 'SCIENCE_COLLECTION', 'LABEL_ERROR_STATE']

 : low_level_data <class 'list'> = '[946707839.0, 30.0, 12.0, 200.0, 0.0, 0.0, 182.28, 0.0, 1.0]'

 : high_level_data <class 'dict'> = '{}'

Knowledge Reporter 1: RENDER_REASONING

 : My low_level_data is [946707839.0, 30.0, 12.0, 200.0, 0.0, 0.0, 182.28, 0.0, 1.0]

 : My high_level_data is {}

Knowledge Reporter 2: RENDER_REASONING

 : My low_level_data is [946707839.0, 30.0, 12.0, 200.0, 0.0, 0.0, 182.28, 0.0, 1.0]

 : My high_level_data is {}
...
```
