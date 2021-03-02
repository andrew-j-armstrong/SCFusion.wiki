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
| Name | Race name |
| [BuildingStatuses](#BuildingStatus) | |
| [Buildings](#Building) | |
| [Units](#Unit) | |
| [Research](#Research) | !! The list and the item are both named `Research` |
| Commands | Commands that can be issued to this race |
| Targets | Targets available for this race |

## BuildingStatus
| Subelement | Description |
| --- | --- |
| Name | Status name |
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

## Building
| Subelement | Description |
| --- | --- |
| Name | Building name |
| ProvidedSupply | Number of supply units provided |
| IsBase | `True` if building represents a base |
| IsGeyserBuilding | `True` if building produces Gas |
| StartingEnergy | Quantity of energy when building is finished or when game starts |
| MaxEnergy | Maximum quantity of energy that this building can have |
| EnergyRechargeRate | Quantity of energy recharged each second |
| GameStartCount | Number of buildings of this kind at the start of the game |
| GameStartLarvaeCount | Number of larvae at the start of the game |
| InitialLarvaeCount | Number of larvae when building is finished |
| MaxLarvaeSpawningCount | Larvae production is stopped when this larvae count is reached on this building |
| MaxLarvaeCount| Maximum number of larvae on this building |
| LarvaeSpawnTime | Number of seconds it takes to spawn one larva |
| GameStartStatus | Status of the building at the start of the game |
| DoubleQueue | `True` if this building has a double production queue |

## Unit
| Subelement | Description |
| --- | --- |
| Name | Unit name |
| ProvidedSupply | Number of supply units provided |
| SupplyCost | Number of supply units taken up |
| IsWorker | `True` if this a worker unit (counts towards minerals/gas income) |
| IsUnique | `True` if the player can have only one of this kind |
| StartingEnergy | Quantity of starting energy when unit is finished |
| MaxEnergy | Maximum quantity of energy that this unit can have |
| EnergyRechargeRate | Quantity of energy recharged each second |
| GameStartCount | Number of units of this kind at the start of the game |
| MineralIncomeRate | Quantity of minerals mined each second (does not apply to workers, only MULEs) |
| ExpirationTime | Number of seconds this unit lives |

## Research
| Subelement | Description |
| --- | --- |
| Name | Research name |
| DeprecateResearch | Name of research to deprecate when this research starts |

