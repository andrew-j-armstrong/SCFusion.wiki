# Examples
[Current XML files](https://github.com/andrew-j-armstrong/SCFusion/tree/master/main/Versions)

# Specification

## Data
| Subelement | Description |
| --- | --- |
| XMLFileVersion | |
| GameShortDescription | Short name of the game displayed in dropdown |
| GameLongDescription | |
| MinVersion | Version of the game |
| [Races](#Race) | List of races in game |

## Race
| Subelement | Description |
| --- | --- |
| Name | |
| [BuildingStatuses](#BuildingStatus) | |
| Buildings | |
| Units | |
| Research | |
| Commands | Commands that can be issued to this race |
| Targets | Targets available for this race |

## BuildingStatus
| Subelement | Description |
| --- | --- |
| Name | |
| ProductionBoostFactor | Production boost factor given by this status |
| IsVisual| `True` if this status should be drawn in Visual output |

Example:
```
<BuildingStatus>
  <Name>Chrono Boost</Name>
  <ProductionBoostFactor>1.5</ProductionBoostFactor>
  <IsVisual>True</IsVisual>
</BuildingStatus>
```