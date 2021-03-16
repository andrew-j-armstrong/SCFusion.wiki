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
| [Commands](#Command) | Commands that can be issued to this race |
| [Targets](#Target) | Targets available for this race |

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

## Command
| Attribute | Description |
| --- | --- |
| category | possible values: [MoveWorkers](#MoveWorkers-command), [BuildBuilding](#BuildBuilding-command), [BuildingAbility](#BuildingAbility-command), [CancelBuilding](#CancelBuilding-command), [BuildUnit](#BuildUnit-command), [UnitAbility](#UnitAbility-command), [Research](#Research-command), [Sequence](#Sequence-command), [Multi](#Multi-command) |

### MoveWorkers command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| BuildingRequirement | Name of building required for this command (can be used multiple times) |
| MoveToGas | `True` means workers move from minerals to gas, `False` means workers move from gas to minerals |
| WorkerCount | Number of workers moving |

### BuildBuilding command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| BuildingRequirement | Name of building required for this command (can be used multiple times) |
| InitialBuildingStatus | Name of status to be applied to building after it's finished (can be used multiple times) |
| [BuildingComplete](#BuildingComplete) | Name of building to be constructed |
| [TargetBuilding](#TargetBuilding) | Name of the second building involved in ability |
| WorkerTravelTime | Number of seconds the worker is taken off minerals |
| [OccupyWorker](#OccupyWorker) | `True` if worker is taken off minerals while the building is constructed |
| ConsumeWorker | `True` if worker is consumed when building is finished |
| [SpawnBase](#SpawnBase) | `True` if the building must be considered a base when finished |
| MineralCost | Amount of minerals spent when starting construction |
| GasCost | Amount of gas spent when starting construction |

### BuildingAbility command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| IsAutoCastAbility | `True` if ability is auto-casted |
| BuildingRequirement | Name of building required for this command (can be used multiple times) |
| ResearchRequirement | Name of research required for this command (can be used multiple times) |
| [SourceBuilding](#SourceBuilding) | Name of building applying this ability |
| RequiresSourceBuildingStatus | Name of status the source building must have (can be used multiple times) |
| RequiresSourceBuildingStatusAbsent | Name of status the source building must not have (can be used multiple times) |
| [TargetBuilding](#TargetBuilding) | Name of building having this ability applied |
| CanTargetSelf | `True` if ability can be applied to self; otherwise can only be applied to other buildings (of the same kind or not) |
| RequiresTargetBuildingStatusAbsent | Name of status the target building must not have (can be used multiple times) |
| [MorphSourceBuilding](#MorphSourceBuilding) | Name of building replacing the source building |
| [MorphTargetBuilding](#MorphTargetBuilding) | Name of building replacing the target building |
| [BuildingComplete](#BuildingComplete) | Name of building to be constructed |
| [UnitComplete](#UnitComplete) | Name of unit spawned by this ability |
| RemovesSourceBuildingStatus | Name of status to remove from source building (can be used multiple times) |
| [AppliesSourceBuildingStatus](#AppliesSourceBuildingStatus) | Name of status to apply to source building (can be used multiple times) |
| [AppliesTargetBuildingStatus](#AppliesTargetBuildingStatus) | Name of status to apply to target building (can be used multiple times) |
| [SpawnBase](#SpawnBase) | `True` if the building must be considered a base when finished |
| MineralCost | Amount of minerals spent when ability is triggered |
| GasCost | Amount of gas spent when ability is triggered |
| EnergyCost | Amount of energy spent from source building when ability is triggered (overrides energy cost specified on `SourceBuilding`) |

### CancelBuilding command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| CancelBuildingUnderConstruction | Name of building to cancel |
| [ProducesWorker](#ProducesWorker) | `True` if cancelling the building refunds one worker |
| RefundMinerals | Amount of minerals refunded |
| RefundGas | Amount of gas refunded |

### BuildUnit command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| BuildingRequirement | Name of building required for this command (can be used multiple times) |
| ResearchRequirement | Name of research required for this command (can be used multiple times) |
| [SourceBuilding](#SourceBuilding) | Name of building spawning this unit |
| RequiresSourceBuildingStatusAbsent | Name of status the source building must not have (can be used multiple times) |
| ConsumesLarva | `True` if larva is consumed when unit production starts |
| [UnitComplete](#UnitComplete) | Name of unit spawned |
| [AppliesSourceBuildingStatus](#AppliesSourceBuildingStatus) | Name of status to apply to source building (can be used multiple times) |
| Queue | `Primary` or `Secondary` for buildings with double queues. Default value: `Single` |
| MineralCost | Amount of minerals spent when unit production starts |
| GasCost | Amount of gas spent when unit production starts |

### UnitAbility command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| IsAutoCastAbility| `True` if this command should not be displayed in text output |
| BuildingRequirement | Name of building required for this command (can be used multiple times) |
| UnitRequirement | Name of unit required for this command (can be used multiple times) |
| ResearchRequirement | Name of research required for this command (can be used multiple times) |
| [BuildingComplete](#BuildingComplete) | Name of building to construct |
| [UnitComplete](#UnitComplete) | Name of unit to spawn |
| MineralCost | Amount of minerals spent when unit production starts |
| GasCost | Amount of gas spent when unit production starts |
| [SourceUnit](#SourceUnit) | Name of unit applying this ability |
| [TargetUnit](#TargetUnit) | Name of unit having this ability applied |
| [TargetBuilding](#TargetBuilding) | Name of building having this ability applied |
| RequiresTargetBuildingStatusAbsent | Name of status the target building must not have (can be used multiple times) |
| [AppliesTargetBuildingStatus](#AppliesTargetBuildingStatus) | Name of status to apply to target building (can be used multiple times) |
| [SpawnTargetBuildingBonusLarvae](#SpawnTargetBuildingBonusLarvae) | Number of larvae to spawn on target building |
| [MorphSourceUnit](#MorphSourceUnit) | Name of unit replacing current unit |

### Research command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| BuildingRequirement | Name of building required for this command (can be used multiple times) |
| ResearchRequirement | Name of research required for this command (can be used multiple times) |
| [SourceBuilding](#SourceBuilding) | Name of building doing the research |
| RequiresSourceBuildingStatusAbsent | Name of status the source building must not have (can be used multiple times) |
| [AppliesSourceBuildingStatus](#AppliesSourceBuildingStatus) | Name of status to apply to source building (can be used multiple times) |
| [ResearchComplete](#ResearchComplete) | Name of research to complete |
| Queue | `Primary` or `Secondary` for buildings with double queues. Default value: `Single` |
| MineralCost | Amount of minerals spent when unit production starts |
| GasCost | Amount of gas spent when unit production starts |

### Sequence command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| SubCommand | Name of command |

Example:
```
<Command category="Sequence">
  <Name>Extractor Trick Drone</Name>
  <SubCommand>Build Extractor</SubCommand>
  <SubCommand>Build Drone</SubCommand>
  <SubCommand>Cancel Extractor</SubCommand>
</Command>
```

### Multi command
| Subelement | Description |
| --- | --- |
| Name | Name of command |
| AvailableToGeneticAlgorithm | `False` if this command should not be directly used |
| SubCommand | Name of command |

Note: Each SubCommand should have `AvailableToGeneticAlgorithm` set to `False`.

Example:
```
<Command category="Multi">
  <Name>Build SCV</Name>
  <SubCommand>Build SCV From Planetary Fortress</SubCommand>
  <SubCommand>Build SCV From Orbital Command</SubCommand>
  <SubCommand>Build SCV From Command Center</SubCommand>
</Command>
```


## BuildingComplete 
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before building spawned |

## UnitComplete
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before unit is spawned |
| occupiesSourceBuilding | `True` if source building can modify unit production time (only for BuildUnit command) |

## ResearchComplete
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before research is completed |

## SourceBuilding
| Attribute | Description |
| --- | --- |
| energy | Amount of energy spent from source building |

## TargetBuilding
| Attribute | Description |
| --- | --- |
| consume | `True` if target building is consumed |

## SourceUnit
| Attribute | Description |
| --- | --- |
| consume | `True` if source unit is consumed |
| energy | Amount of energy spent from source unit |

## TargetUnit
| Attribute | Description |
| --- | --- |
| consume | `True` if target unit is consumed |

## OccupyWorker
| Attribute | Description |
| --- | --- |
| time | Number of seconds the worker is taken off minerals |

## SpawnBase
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before base is spawned |

## MorphSourceBuilding
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before source building is replaced |

## MorphTargetBuilding
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before target building is replaced |

## AppliesSourceBuildingStatus
| Attribute | Description |
| --- | --- |
| delay | Number of seconds to wait before status is applied to source building (only for BuildingAbility command) |
| duration | Number of seconds to wait before status is removed from source building (starts after `delay`) |

## AppliesTargetBuildingStatus
| Attribute | Description |
| --- | --- |
| duration | Number of seconds to wait before status is removed from target building |

## ProducesWorker
| Attribute | Description |
| --- | --- |
| travelTime | Number of seconds to wait before worker starts mining |

## SpawnTargetBuildingBonusLarvae
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before larvae is spawned |

## MorphSourceUnit
| Attribute | Description |
| --- | --- |
| time | Number of seconds to wait before source unit is replaced |


## Target
| Attribute | Description |
| --- | --- |
| category | possible values: [BuildingCount](#BuildingCount-target), [BuildingAbility](#BuildingAbility-target), [BuildingStatus](#BuildingStatus-target), [BuildingStatusDuration](#BuildingStatusDuration-target), [UnitCount](#UnitCount-target), [UnitAbility](#UnitAbility-target), [Research](#Research-target) |

### BuildingCount target
| Subelement | Description |
| --- | --- |
| Name | Name of target (building) |
| AddBuildingCount | Name of building that counts as target (multiple elements for multiple buildings) |
| DisplayInResults | `False` if this target must be omitted from results |

Example:
```
<Target category="BuildingCount">
  <Name>Barracks</Name>
  <AddBuildingCount>Barracks</AddBuildingCount>
  <AddBuildingCount>Barracks With Reactor</AddBuildingCount>
  <AddBuildingCount>Barracks With Tech Lab</AddBuildingCount>
  <AddBuildingCount>Flying Barracks</AddBuildingCount>
</Target>
```

### BuildingAbility target
| Subelement | Description |
| --- | --- |
| Name | Name of target (ability) |
| SourceBuilding | Name of source building |
| EnergyRequired | Amount of energy required for the ability |
| DisplayInResults | `False` if this target must be omitted from results |

Example:
```
<Target category="BuildingAbility">
  <Name>Scanner Sweeps Available</Name>
  <SourceBuilding>Orbital Command</SourceBuilding>
  <EnergyRequired>50</EnergyRequired>
</Target>
```

### BuildingStatus target
| Subelement | Description |
| --- | --- |
| Name | Name of target (status) |
| [RequireBuildingStatus](#RequireBuildingStatus) | Name of building that must have the status |
| DisplayInResults | `False` if this target must be omitted from results |

Example:
```
<Target category="BuildingStatus">
  <Name>Nuke</Name>
  <RequireBuildingStatus status="Nuke">Ghost Academy</RequireBuildingStatus>
</Target>
```

### BuildingStatusDuration target
| Subelement | Description |
| --- | --- |
| Name | Name of target (status) |
| [RequireBuildingStatus](#RequireBuildingStatus) | Name of building that must have the status |
| DisplayInResults | `False` if this target must be omitted from results |

Example:
```
<Target category="BuildingStatusDuration">
  <Name>Constant Probe Production</Name>
  <DisplayInResults>False</DisplayInResults>
  <RequireBuildingStatus status="Busy">Nexus</RequireBuildingStatus>
</Target>
```

### UnitCount target
| Subelement | Description |
| --- | --- |
| Name | Name of target (unit) |
| AddUnitCount | Name of unit that counts as target (multiple elements for multiple units) |
| AddTotalLarvae | If present, adds number of larvae to target |
| DisplayInResults | `False` if this target must be omitted from results |

Example: 
```
<Target category="UnitCount">
  <Name>Hellion or Hellbat</Name>
  <DisplayInResults>False</DisplayInResults>
  <AddUnitCount>Hellion</AddUnitCount>
  <AddUnitCount>Hellbat</AddUnitCount>
</Target>
```

### UnitAbility target
| Subelement | Description |
| --- | --- |
| Name | Name of target (ability) |
| [SourceUnit](#SourceUnit) | Name of target (unit) |
| DisplayInResults | `False` if this target must be omitted from results |

Example:
```
<Target category="UnitAbility">
  <Name>Changelings Available</Name>
  <SourceUnit energy="50">Overseer</SourceUnit>
</Target>
```

### Research target
| Subelement | Description |
| --- | --- |
| Name | Name of target (research) |
| Research | Name of research that counts as target (multiple elements for multiple research) |
| DisplayInResults | `False` if this target must be omitted from results |

Example:
```
<Target category="Research">
  <Name>Stimpack</Name>
  <Research>Stimpack</Research>
</Target>
```

## RequireBuildingStatus
| Attribute | Description |
| --- | --- |
| status | Name of the required status |

## SourceUnit
| Attribute | Description |
| --- | --- |
| energy | Amount of energy required on the unit |

# Examples
[Current XML files](https://github.com/andrew-j-armstrong/SCFusion/tree/master/main/Versions)
