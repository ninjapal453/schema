# WoW DB Schema Snapshot (2025-08-21T22:58:23+02:00)

- Base de datos: `acore_world`  — Host: `localhost` — Usuario: `root`
- Tablas incluidas: quest_template quest_template_addon locales_quest creature_template creature_queststarter creature_questender item_template locales_item gameobject_template creature_loot_template reference_loot_template npc_text gossip_menu gossip_menu_option conditions

## quest_template

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
ID | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
QuestType | tinyint unsigned | NULL | NO |  | 2 |  | select,insert,update,references | 
QuestLevel | smallint | NULL | NO |  | 1 |  | select,insert,update,references | 
MinLevel | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
QuestSortID | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
QuestInfoID | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
SuggestedGroupNum | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredFactionId1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredFactionId2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredFactionValue1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredFactionValue2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardNextQuest | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardXPDifficulty | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardMoney | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardMoneyDifficulty | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardDisplaySpell | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardSpell | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardHonor | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardKillHonor | float | NULL | NO |  | 0 |  | select,insert,update,references | 
StartItem | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Flags | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredPlayerKills | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardItem1 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardAmount1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardItem2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardAmount2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardItem3 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardAmount3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardItem4 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardAmount4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDrop1 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDropQuantity1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDrop2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDropQuantity2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDrop3 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDropQuantity3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDrop4 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemDropQuantity4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemID1 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemQuantity1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemID2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemQuantity2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemID3 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemQuantity3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemID4 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemQuantity4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemID5 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemQuantity5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemID6 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardChoiceItemQuantity6 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
POIContinent | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
POIx | float | NULL | NO |  | 0 |  | select,insert,update,references | 
POIy | float | NULL | NO |  | 0 |  | select,insert,update,references | 
POIPriority | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardTitle | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardTalents | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardArenaPoints | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionID1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | faction id from Faction.dbc in this case
RewardFactionValue1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionOverride1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionID2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | faction id from Faction.dbc in this case
RewardFactionValue2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionOverride2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionID3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | faction id from Faction.dbc in this case
RewardFactionValue3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionOverride3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionID4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | faction id from Faction.dbc in this case
RewardFactionValue4 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionOverride4 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionID5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | faction id from Faction.dbc in this case
RewardFactionValue5 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardFactionOverride5 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
TimeAllowed | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
AllowableRaces | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
LogTitle | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
LogDescription | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
QuestDescription | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
AreaDescription | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
QuestCompletionLog | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
RequiredNpcOrGo1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGo2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGo3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGo4 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGoCount1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGoCount2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGoCount3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredNpcOrGoCount4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemId1 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemId2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemId3 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemId4 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemId5 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemId6 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemCount1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemCount2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemCount3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemCount4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemCount5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredItemCount6 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Unknown0 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ObjectiveText1 | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
ObjectiveText2 | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
ObjectiveText3 | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
ObjectiveText4 | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
VerifiedBuild | int | NULL | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: quest_template
Create Table: CREATE TABLE `quest_template` (
  `ID` int unsigned NOT NULL DEFAULT '0',
  `QuestType` tinyint unsigned NOT NULL DEFAULT '2',
  `QuestLevel` smallint NOT NULL DEFAULT '1',
  `MinLevel` tinyint unsigned NOT NULL DEFAULT '0',
  `QuestSortID` smallint NOT NULL DEFAULT '0',
  `QuestInfoID` smallint unsigned NOT NULL DEFAULT '0',
  `SuggestedGroupNum` tinyint unsigned NOT NULL DEFAULT '0',
  `RequiredFactionId1` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredFactionId2` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredFactionValue1` int NOT NULL DEFAULT '0',
  `RequiredFactionValue2` int NOT NULL DEFAULT '0',
  `RewardNextQuest` int unsigned NOT NULL DEFAULT '0',
  `RewardXPDifficulty` tinyint unsigned NOT NULL DEFAULT '0',
  `RewardMoney` int NOT NULL DEFAULT '0',
  `RewardMoneyDifficulty` int unsigned NOT NULL DEFAULT '0',
  `RewardDisplaySpell` int unsigned NOT NULL DEFAULT '0',
  `RewardSpell` int NOT NULL DEFAULT '0',
  `RewardHonor` int NOT NULL DEFAULT '0',
  `RewardKillHonor` float NOT NULL DEFAULT '0',
  `StartItem` int unsigned NOT NULL DEFAULT '0',
  `Flags` int unsigned NOT NULL DEFAULT '0',
  `RequiredPlayerKills` tinyint unsigned NOT NULL DEFAULT '0',
  `RewardItem1` int unsigned NOT NULL DEFAULT '0',
  `RewardAmount1` smallint unsigned NOT NULL DEFAULT '0',
  `RewardItem2` int unsigned NOT NULL DEFAULT '0',
  `RewardAmount2` smallint unsigned NOT NULL DEFAULT '0',
  `RewardItem3` int unsigned NOT NULL DEFAULT '0',
  `RewardAmount3` smallint unsigned NOT NULL DEFAULT '0',
  `RewardItem4` int unsigned NOT NULL DEFAULT '0',
  `RewardAmount4` smallint unsigned NOT NULL DEFAULT '0',
  `ItemDrop1` int unsigned NOT NULL DEFAULT '0',
  `ItemDropQuantity1` smallint unsigned NOT NULL DEFAULT '0',
  `ItemDrop2` int unsigned NOT NULL DEFAULT '0',
  `ItemDropQuantity2` smallint unsigned NOT NULL DEFAULT '0',
  `ItemDrop3` int unsigned NOT NULL DEFAULT '0',
  `ItemDropQuantity3` smallint unsigned NOT NULL DEFAULT '0',
  `ItemDrop4` int unsigned NOT NULL DEFAULT '0',
  `ItemDropQuantity4` smallint unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemID1` int unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemQuantity1` smallint unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemID2` int unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemQuantity2` smallint unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemID3` int unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemQuantity3` smallint unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemID4` int unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemQuantity4` smallint unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemID5` int unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemQuantity5` smallint unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemID6` int unsigned NOT NULL DEFAULT '0',
  `RewardChoiceItemQuantity6` smallint unsigned NOT NULL DEFAULT '0',
  `POIContinent` smallint unsigned NOT NULL DEFAULT '0',
  `POIx` float NOT NULL DEFAULT '0',
  `POIy` float NOT NULL DEFAULT '0',
  `POIPriority` int unsigned NOT NULL DEFAULT '0',
  `RewardTitle` tinyint unsigned NOT NULL DEFAULT '0',
  `RewardTalents` tinyint unsigned NOT NULL DEFAULT '0',
  `RewardArenaPoints` smallint unsigned NOT NULL DEFAULT '0',
  `RewardFactionID1` smallint unsigned NOT NULL DEFAULT '0' COMMENT 'faction id from Faction.dbc in this case',
  `RewardFactionValue1` int NOT NULL DEFAULT '0',
  `RewardFactionOverride1` int NOT NULL DEFAULT '0',
  `RewardFactionID2` smallint unsigned NOT NULL DEFAULT '0' COMMENT 'faction id from Faction.dbc in this case',
  `RewardFactionValue2` int NOT NULL DEFAULT '0',
  `RewardFactionOverride2` int NOT NULL DEFAULT '0',
  `RewardFactionID3` smallint unsigned NOT NULL DEFAULT '0' COMMENT 'faction id from Faction.dbc in this case',
  `RewardFactionValue3` int NOT NULL DEFAULT '0',
  `RewardFactionOverride3` int NOT NULL DEFAULT '0',
  `RewardFactionID4` smallint unsigned NOT NULL DEFAULT '0' COMMENT 'faction id from Faction.dbc in this case',
  `RewardFactionValue4` int NOT NULL DEFAULT '0',
  `RewardFactionOverride4` int NOT NULL DEFAULT '0',
  `RewardFactionID5` smallint unsigned NOT NULL DEFAULT '0' COMMENT 'faction id from Faction.dbc in this case',
  `RewardFactionValue5` int NOT NULL DEFAULT '0',
  `RewardFactionOverride5` int NOT NULL DEFAULT '0',
  `TimeAllowed` int unsigned NOT NULL DEFAULT '0',
  `AllowableRaces` int unsigned NOT NULL DEFAULT '0',
  `LogTitle` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `LogDescription` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `QuestDescription` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `AreaDescription` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `QuestCompletionLog` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `RequiredNpcOrGo1` int NOT NULL DEFAULT '0',
  `RequiredNpcOrGo2` int NOT NULL DEFAULT '0',
  `RequiredNpcOrGo3` int NOT NULL DEFAULT '0',
  `RequiredNpcOrGo4` int NOT NULL DEFAULT '0',
  `RequiredNpcOrGoCount1` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredNpcOrGoCount2` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredNpcOrGoCount3` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredNpcOrGoCount4` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredItemId1` int unsigned NOT NULL DEFAULT '0',
  `RequiredItemId2` int unsigned NOT NULL DEFAULT '0',
  `RequiredItemId3` int unsigned NOT NULL DEFAULT '0',
  `RequiredItemId4` int unsigned NOT NULL DEFAULT '0',
  `RequiredItemId5` int unsigned NOT NULL DEFAULT '0',
  `RequiredItemId6` int unsigned NOT NULL DEFAULT '0',
  `RequiredItemCount1` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredItemCount2` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredItemCount3` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredItemCount4` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredItemCount5` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredItemCount6` smallint unsigned NOT NULL DEFAULT '0',
  `Unknown0` tinyint unsigned NOT NULL DEFAULT '0',
  `ObjectiveText1` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `ObjectiveText2` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `ObjectiveText3` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `ObjectiveText4` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `VerifiedBuild` int DEFAULT NULL,
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Quest System'

---

## quest_template_addon

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
ID | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
MaxLevel | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
AllowableClasses | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
SourceSpellID | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
PrevQuestID | int | NULL | NO |  | 0 |  | select,insert,update,references | 
NextQuestID | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ExclusiveGroup | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardMailTemplateID | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RewardMailDelay | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredSkillID | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredSkillPoints | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredMinRepFaction | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredMaxRepFaction | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredMinRepValue | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredMaxRepValue | int | NULL | NO |  | 0 |  | select,insert,update,references | 
ProvidedItemCount | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
SpecialFlags | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: quest_template_addon
Create Table: CREATE TABLE `quest_template_addon` (
  `ID` int unsigned NOT NULL DEFAULT '0',
  `MaxLevel` tinyint unsigned NOT NULL DEFAULT '0',
  `AllowableClasses` int unsigned NOT NULL DEFAULT '0',
  `SourceSpellID` int unsigned NOT NULL DEFAULT '0',
  `PrevQuestID` int NOT NULL DEFAULT '0',
  `NextQuestID` int unsigned NOT NULL DEFAULT '0',
  `ExclusiveGroup` int NOT NULL DEFAULT '0',
  `RewardMailTemplateID` int unsigned NOT NULL DEFAULT '0',
  `RewardMailDelay` int unsigned NOT NULL DEFAULT '0',
  `RequiredSkillID` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredSkillPoints` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredMinRepFaction` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredMaxRepFaction` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredMinRepValue` int NOT NULL DEFAULT '0',
  `RequiredMaxRepValue` int NOT NULL DEFAULT '0',
  `ProvidedItemCount` tinyint unsigned NOT NULL DEFAULT '0',
  `SpecialFlags` int unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci

---

## locales_quest

### Columnas (SHOW FULL COLUMNS)
_(Tabla no existe en este esquema)_

---

## creature_template

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
entry | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
difficulty_entry_1 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
difficulty_entry_2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
difficulty_entry_3 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
KillCredit1 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
KillCredit2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
name | char(100) | utf8mb4_unicode_ci | NO | MUL | 0 |  | select,insert,update,references | 
subname | char(100) | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
IconName | char(100) | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
gossip_menu_id | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
minlevel | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
maxlevel | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
exp | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
faction | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
npcflag | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
speed_walk | float | NULL | NO |  | 1 |  | select,insert,update,references | Result of 2.5/2.5, most common value
speed_run | float | NULL | NO |  | 1.14286 |  | select,insert,update,references | Result of 8.0/7.0, most common value
speed_swim | float | NULL | NO |  | 1 |  | select,insert,update,references | 
speed_flight | float | NULL | NO |  | 1 |  | select,insert,update,references | 
detection_range | float | NULL | NO |  | 20 |  | select,insert,update,references | 
scale | float | NULL | NO |  | 1 |  | select,insert,update,references | 
rank | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
dmgschool | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
DamageModifier | float | NULL | NO |  | 1 |  | select,insert,update,references | 
BaseAttackTime | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RangeAttackTime | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
BaseVariance | float | NULL | NO |  | 1 |  | select,insert,update,references | 
RangeVariance | float | NULL | NO |  | 1 |  | select,insert,update,references | 
unit_class | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
unit_flags | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
unit_flags2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
dynamicflags | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
family | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
trainer_type | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
trainer_spell | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
trainer_class | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
trainer_race | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
type | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
type_flags | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
lootid | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
pickpocketloot | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
skinloot | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
PetSpellDataId | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
VehicleId | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
mingold | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
maxgold | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
AIName | char(64) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
MovementType | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
HoverHeight | float | NULL | NO |  | 1 |  | select,insert,update,references | 
HealthModifier | float | NULL | NO |  | 1 |  | select,insert,update,references | 
ManaModifier | float | NULL | NO |  | 1 |  | select,insert,update,references | 
ArmorModifier | float | NULL | NO |  | 1 |  | select,insert,update,references | 
ExperienceModifier | float | NULL | NO |  | 1 |  | select,insert,update,references | 
RacialLeader | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
movementId | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RegenHealth | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
mechanic_immune_mask | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spell_school_immune_mask | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
flags_extra | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ScriptName | char(64) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
VerifiedBuild | int | NULL | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: creature_template
Create Table: CREATE TABLE `creature_template` (
  `entry` int unsigned NOT NULL DEFAULT '0',
  `difficulty_entry_1` int unsigned NOT NULL DEFAULT '0',
  `difficulty_entry_2` int unsigned NOT NULL DEFAULT '0',
  `difficulty_entry_3` int unsigned NOT NULL DEFAULT '0',
  `KillCredit1` int unsigned NOT NULL DEFAULT '0',
  `KillCredit2` int unsigned NOT NULL DEFAULT '0',
  `name` char(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '0',
  `subname` char(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `IconName` char(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `gossip_menu_id` int unsigned NOT NULL DEFAULT '0',
  `minlevel` tinyint unsigned NOT NULL DEFAULT '1',
  `maxlevel` tinyint unsigned NOT NULL DEFAULT '1',
  `exp` smallint NOT NULL DEFAULT '0',
  `faction` smallint unsigned NOT NULL DEFAULT '0',
  `npcflag` int unsigned NOT NULL DEFAULT '0',
  `speed_walk` float NOT NULL DEFAULT '1' COMMENT 'Result of 2.5/2.5, most common value',
  `speed_run` float NOT NULL DEFAULT '1.14286' COMMENT 'Result of 8.0/7.0, most common value',
  `speed_swim` float NOT NULL DEFAULT '1',
  `speed_flight` float NOT NULL DEFAULT '1',
  `detection_range` float NOT NULL DEFAULT '20',
  `scale` float NOT NULL DEFAULT '1',
  `rank` tinyint unsigned NOT NULL DEFAULT '0',
  `dmgschool` tinyint NOT NULL DEFAULT '0',
  `DamageModifier` float NOT NULL DEFAULT '1',
  `BaseAttackTime` int unsigned NOT NULL DEFAULT '0',
  `RangeAttackTime` int unsigned NOT NULL DEFAULT '0',
  `BaseVariance` float NOT NULL DEFAULT '1',
  `RangeVariance` float NOT NULL DEFAULT '1',
  `unit_class` tinyint unsigned NOT NULL DEFAULT '0',
  `unit_flags` int unsigned NOT NULL DEFAULT '0',
  `unit_flags2` int unsigned NOT NULL DEFAULT '0',
  `dynamicflags` int unsigned NOT NULL DEFAULT '0',
  `family` tinyint NOT NULL DEFAULT '0',
  `trainer_type` tinyint NOT NULL DEFAULT '0',
  `trainer_spell` int unsigned NOT NULL DEFAULT '0',
  `trainer_class` tinyint unsigned NOT NULL DEFAULT '0',
  `trainer_race` tinyint unsigned NOT NULL DEFAULT '0',
  `type` tinyint unsigned NOT NULL DEFAULT '0',
  `type_flags` int unsigned NOT NULL DEFAULT '0',
  `lootid` int unsigned NOT NULL DEFAULT '0',
  `pickpocketloot` int unsigned NOT NULL DEFAULT '0',
  `skinloot` int unsigned NOT NULL DEFAULT '0',
  `PetSpellDataId` int unsigned NOT NULL DEFAULT '0',
  `VehicleId` int unsigned NOT NULL DEFAULT '0',
  `mingold` int unsigned NOT NULL DEFAULT '0',
  `maxgold` int unsigned NOT NULL DEFAULT '0',
  `AIName` char(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `MovementType` tinyint unsigned NOT NULL DEFAULT '0',
  `HoverHeight` float NOT NULL DEFAULT '1',
  `HealthModifier` float NOT NULL DEFAULT '1',
  `ManaModifier` float NOT NULL DEFAULT '1',
  `ArmorModifier` float NOT NULL DEFAULT '1',
  `ExperienceModifier` float NOT NULL DEFAULT '1',
  `RacialLeader` tinyint unsigned NOT NULL DEFAULT '0',
  `movementId` int unsigned NOT NULL DEFAULT '0',
  `RegenHealth` tinyint unsigned NOT NULL DEFAULT '1',
  `mechanic_immune_mask` int unsigned NOT NULL DEFAULT '0',
  `spell_school_immune_mask` int unsigned NOT NULL DEFAULT '0',
  `flags_extra` int unsigned NOT NULL DEFAULT '0',
  `ScriptName` char(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `VerifiedBuild` int DEFAULT NULL,
  PRIMARY KEY (`entry`),
  KEY `idx_name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Creature System'

---

## creature_queststarter

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
id | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | Identifier
quest | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | Quest Identifier

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: creature_queststarter
Create Table: CREATE TABLE `creature_queststarter` (
  `id` int unsigned NOT NULL DEFAULT '0' COMMENT 'Identifier',
  `quest` int unsigned NOT NULL DEFAULT '0' COMMENT 'Quest Identifier',
  PRIMARY KEY (`id`,`quest`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Creature System'

---

## creature_questender

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
id | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | Identifier
quest | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | Quest Identifier

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: creature_questender
Create Table: CREATE TABLE `creature_questender` (
  `id` int unsigned NOT NULL DEFAULT '0' COMMENT 'Identifier',
  `quest` int unsigned NOT NULL DEFAULT '0' COMMENT 'Quest Identifier',
  PRIMARY KEY (`id`,`quest`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Creature System'

---

## item_template

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
entry | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
class | tinyint unsigned | NULL | NO | MUL | 0 |  | select,insert,update,references | 
subclass | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
SoundOverrideSubclass | tinyint | NULL | NO |  | -1 |  | select,insert,update,references | 
name | varchar(255) | utf8mb4_unicode_ci | NO | MUL |  |  | select,insert,update,references | 
displayid | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Quality | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Flags | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
FlagsExtra | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
BuyCount | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
BuyPrice | bigint | NULL | NO |  | 0 |  | select,insert,update,references | 
SellPrice | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
InventoryType | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
AllowableClass | int | NULL | NO |  | -1 |  | select,insert,update,references | 
AllowableRace | int | NULL | NO |  | -1 |  | select,insert,update,references | 
ItemLevel | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredLevel | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredSkill | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredSkillRank | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
requiredspell | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
requiredhonorrank | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredCityRank | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredReputationFaction | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredReputationRank | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
maxcount | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stackable | int | NULL | YES |  | 1 |  | select,insert,update,references | 
ContainerSlots | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type1 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type2 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type3 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type4 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value4 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type5 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value5 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type6 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value6 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type7 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value7 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type8 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value8 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type9 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value9 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_type10 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
stat_value10 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
ScalingStatDistribution | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
ScalingStatValue | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
dmg_min1 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
dmg_max1 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
dmg_type1 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
dmg_min2 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
dmg_max2 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
dmg_type2 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
armor | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
holy_res | smallint | NULL | YES |  | NULL |  | select,insert,update,references | 
fire_res | smallint | NULL | YES |  | NULL |  | select,insert,update,references | 
nature_res | smallint | NULL | YES |  | NULL |  | select,insert,update,references | 
frost_res | smallint | NULL | YES |  | NULL |  | select,insert,update,references | 
shadow_res | smallint | NULL | YES |  | NULL |  | select,insert,update,references | 
arcane_res | smallint | NULL | YES |  | NULL |  | select,insert,update,references | 
delay | smallint unsigned | NULL | NO |  | 1000 |  | select,insert,update,references | 
ammo_type | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RangedModRange | float | NULL | NO |  | 0 |  | select,insert,update,references | 
spellid_1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
spelltrigger_1 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcharges_1 | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
spellppmRate_1 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcooldown_1 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellcategory_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcategorycooldown_1 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellid_2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
spelltrigger_2 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcharges_2 | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
spellppmRate_2 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcooldown_2 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellcategory_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcategorycooldown_2 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellid_3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
spelltrigger_3 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcharges_3 | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
spellppmRate_3 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcooldown_3 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellcategory_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcategorycooldown_3 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellid_4 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
spelltrigger_4 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcharges_4 | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
spellppmRate_4 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcooldown_4 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellcategory_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcategorycooldown_4 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellid_5 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
spelltrigger_5 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcharges_5 | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
spellppmRate_5 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcooldown_5 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
spellcategory_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
spellcategorycooldown_5 | int | NULL | NO |  | -1 |  | select,insert,update,references | 
bonding | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
description | varchar(255) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
PageText | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
LanguageID | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
PageMaterial | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
startquest | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
lockid | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Material | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
sheath | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
RandomProperty | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RandomSuffix | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
block | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
itemset | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
MaxDurability | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
area | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Map | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
BagFamily | int | NULL | NO |  | 0 |  | select,insert,update,references | 
TotemCategory | int | NULL | NO |  | 0 |  | select,insert,update,references | 
socketColor_1 | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
socketContent_1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
socketColor_2 | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
socketContent_2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
socketColor_3 | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
socketContent_3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
socketBonus | int | NULL | NO |  | 0 |  | select,insert,update,references | 
GemProperties | int | NULL | NO |  | 0 |  | select,insert,update,references | 
RequiredDisenchantSkill | smallint | NULL | NO |  | -1 |  | select,insert,update,references | 
ArmorDamageModifier | float | NULL | NO |  | 0 |  | select,insert,update,references | 
duration | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ItemLimitCategory | smallint | NULL | NO |  | 0 |  | select,insert,update,references | 
HolidayId | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ScriptName | varchar(64) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
DisenchantID | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
FoodType | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
minMoneyLoot | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
maxMoneyLoot | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
flagsCustom | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
VerifiedBuild | int | NULL | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: item_template
Create Table: CREATE TABLE `item_template` (
  `entry` int unsigned NOT NULL DEFAULT '0',
  `class` tinyint unsigned NOT NULL DEFAULT '0',
  `subclass` tinyint unsigned NOT NULL DEFAULT '0',
  `SoundOverrideSubclass` tinyint NOT NULL DEFAULT '-1',
  `name` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `displayid` int unsigned NOT NULL DEFAULT '0',
  `Quality` tinyint unsigned NOT NULL DEFAULT '0',
  `Flags` int unsigned NOT NULL DEFAULT '0',
  `FlagsExtra` int unsigned NOT NULL DEFAULT '0',
  `BuyCount` tinyint unsigned NOT NULL DEFAULT '1',
  `BuyPrice` bigint NOT NULL DEFAULT '0',
  `SellPrice` int unsigned NOT NULL DEFAULT '0',
  `InventoryType` tinyint unsigned NOT NULL DEFAULT '0',
  `AllowableClass` int NOT NULL DEFAULT '-1',
  `AllowableRace` int NOT NULL DEFAULT '-1',
  `ItemLevel` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredLevel` tinyint unsigned NOT NULL DEFAULT '0',
  `RequiredSkill` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredSkillRank` smallint unsigned NOT NULL DEFAULT '0',
  `requiredspell` int unsigned NOT NULL DEFAULT '0',
  `requiredhonorrank` int unsigned NOT NULL DEFAULT '0',
  `RequiredCityRank` int unsigned NOT NULL DEFAULT '0',
  `RequiredReputationFaction` smallint unsigned NOT NULL DEFAULT '0',
  `RequiredReputationRank` smallint unsigned NOT NULL DEFAULT '0',
  `maxcount` int NOT NULL DEFAULT '0',
  `stackable` int DEFAULT '1',
  `ContainerSlots` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_type1` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value1` int NOT NULL DEFAULT '0',
  `stat_type2` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value2` int NOT NULL DEFAULT '0',
  `stat_type3` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value3` int NOT NULL DEFAULT '0',
  `stat_type4` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value4` int NOT NULL DEFAULT '0',
  `stat_type5` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value5` int NOT NULL DEFAULT '0',
  `stat_type6` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value6` int NOT NULL DEFAULT '0',
  `stat_type7` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value7` int NOT NULL DEFAULT '0',
  `stat_type8` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value8` int NOT NULL DEFAULT '0',
  `stat_type9` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value9` int NOT NULL DEFAULT '0',
  `stat_type10` tinyint unsigned NOT NULL DEFAULT '0',
  `stat_value10` int NOT NULL DEFAULT '0',
  `ScalingStatDistribution` smallint NOT NULL DEFAULT '0',
  `ScalingStatValue` int unsigned NOT NULL DEFAULT '0',
  `dmg_min1` float NOT NULL DEFAULT '0',
  `dmg_max1` float NOT NULL DEFAULT '0',
  `dmg_type1` tinyint unsigned NOT NULL DEFAULT '0',
  `dmg_min2` float NOT NULL DEFAULT '0',
  `dmg_max2` float NOT NULL DEFAULT '0',
  `dmg_type2` tinyint unsigned NOT NULL DEFAULT '0',
  `armor` int unsigned NOT NULL DEFAULT '0',
  `holy_res` smallint DEFAULT NULL,
  `fire_res` smallint DEFAULT NULL,
  `nature_res` smallint DEFAULT NULL,
  `frost_res` smallint DEFAULT NULL,
  `shadow_res` smallint DEFAULT NULL,
  `arcane_res` smallint DEFAULT NULL,
  `delay` smallint unsigned NOT NULL DEFAULT '1000',
  `ammo_type` tinyint unsigned NOT NULL DEFAULT '0',
  `RangedModRange` float NOT NULL DEFAULT '0',
  `spellid_1` int NOT NULL DEFAULT '0',
  `spelltrigger_1` tinyint unsigned NOT NULL DEFAULT '0',
  `spellcharges_1` smallint NOT NULL DEFAULT '0',
  `spellppmRate_1` float NOT NULL DEFAULT '0',
  `spellcooldown_1` int NOT NULL DEFAULT '-1',
  `spellcategory_1` smallint unsigned NOT NULL DEFAULT '0',
  `spellcategorycooldown_1` int NOT NULL DEFAULT '-1',
  `spellid_2` int NOT NULL DEFAULT '0',
  `spelltrigger_2` tinyint unsigned NOT NULL DEFAULT '0',
  `spellcharges_2` smallint NOT NULL DEFAULT '0',
  `spellppmRate_2` float NOT NULL DEFAULT '0',
  `spellcooldown_2` int NOT NULL DEFAULT '-1',
  `spellcategory_2` smallint unsigned NOT NULL DEFAULT '0',
  `spellcategorycooldown_2` int NOT NULL DEFAULT '-1',
  `spellid_3` int NOT NULL DEFAULT '0',
  `spelltrigger_3` tinyint unsigned NOT NULL DEFAULT '0',
  `spellcharges_3` smallint NOT NULL DEFAULT '0',
  `spellppmRate_3` float NOT NULL DEFAULT '0',
  `spellcooldown_3` int NOT NULL DEFAULT '-1',
  `spellcategory_3` smallint unsigned NOT NULL DEFAULT '0',
  `spellcategorycooldown_3` int NOT NULL DEFAULT '-1',
  `spellid_4` int NOT NULL DEFAULT '0',
  `spelltrigger_4` tinyint unsigned NOT NULL DEFAULT '0',
  `spellcharges_4` smallint NOT NULL DEFAULT '0',
  `spellppmRate_4` float NOT NULL DEFAULT '0',
  `spellcooldown_4` int NOT NULL DEFAULT '-1',
  `spellcategory_4` smallint unsigned NOT NULL DEFAULT '0',
  `spellcategorycooldown_4` int NOT NULL DEFAULT '-1',
  `spellid_5` int NOT NULL DEFAULT '0',
  `spelltrigger_5` tinyint unsigned NOT NULL DEFAULT '0',
  `spellcharges_5` smallint NOT NULL DEFAULT '0',
  `spellppmRate_5` float NOT NULL DEFAULT '0',
  `spellcooldown_5` int NOT NULL DEFAULT '-1',
  `spellcategory_5` smallint unsigned NOT NULL DEFAULT '0',
  `spellcategorycooldown_5` int NOT NULL DEFAULT '-1',
  `bonding` tinyint unsigned NOT NULL DEFAULT '0',
  `description` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `PageText` int unsigned NOT NULL DEFAULT '0',
  `LanguageID` tinyint unsigned NOT NULL DEFAULT '0',
  `PageMaterial` tinyint unsigned NOT NULL DEFAULT '0',
  `startquest` int unsigned NOT NULL DEFAULT '0',
  `lockid` int unsigned NOT NULL DEFAULT '0',
  `Material` tinyint NOT NULL DEFAULT '0',
  `sheath` tinyint unsigned NOT NULL DEFAULT '0',
  `RandomProperty` int NOT NULL DEFAULT '0',
  `RandomSuffix` int unsigned NOT NULL DEFAULT '0',
  `block` int unsigned NOT NULL DEFAULT '0',
  `itemset` int unsigned NOT NULL DEFAULT '0',
  `MaxDurability` smallint unsigned NOT NULL DEFAULT '0',
  `area` int unsigned NOT NULL DEFAULT '0',
  `Map` smallint NOT NULL DEFAULT '0',
  `BagFamily` int NOT NULL DEFAULT '0',
  `TotemCategory` int NOT NULL DEFAULT '0',
  `socketColor_1` tinyint NOT NULL DEFAULT '0',
  `socketContent_1` int NOT NULL DEFAULT '0',
  `socketColor_2` tinyint NOT NULL DEFAULT '0',
  `socketContent_2` int NOT NULL DEFAULT '0',
  `socketColor_3` tinyint NOT NULL DEFAULT '0',
  `socketContent_3` int NOT NULL DEFAULT '0',
  `socketBonus` int NOT NULL DEFAULT '0',
  `GemProperties` int NOT NULL DEFAULT '0',
  `RequiredDisenchantSkill` smallint NOT NULL DEFAULT '-1',
  `ArmorDamageModifier` float NOT NULL DEFAULT '0',
  `duration` int unsigned NOT NULL DEFAULT '0',
  `ItemLimitCategory` smallint NOT NULL DEFAULT '0',
  `HolidayId` int unsigned NOT NULL DEFAULT '0',
  `ScriptName` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `DisenchantID` int unsigned NOT NULL DEFAULT '0',
  `FoodType` tinyint unsigned NOT NULL DEFAULT '0',
  `minMoneyLoot` int unsigned NOT NULL DEFAULT '0',
  `maxMoneyLoot` int unsigned NOT NULL DEFAULT '0',
  `flagsCustom` int unsigned NOT NULL DEFAULT '0',
  `VerifiedBuild` int DEFAULT NULL,
  PRIMARY KEY (`entry`),
  KEY `idx_name` (`name`(250)),
  KEY `items_index` (`class`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Item System'

---

## locales_item

### Columnas (SHOW FULL COLUMNS)
_(Tabla no existe en este esquema)_

---

## gameobject_template

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
entry | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
type | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
displayId | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
name | varchar(100) | utf8mb4_unicode_ci | NO | MUL |  |  | select,insert,update,references | 
IconName | varchar(100) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
castBarCaption | varchar(100) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
unk1 | varchar(100) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
size | float | NULL | NO |  | 1 |  | select,insert,update,references | 
Data0 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
Data2 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data3 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data4 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data5 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data6 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
Data7 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data8 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data9 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data10 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data11 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data12 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data13 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data14 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data15 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data16 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data17 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data18 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data19 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data20 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data21 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data22 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Data23 | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
AIName | char(64) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
ScriptName | varchar(64) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
VerifiedBuild | int | NULL | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: gameobject_template
Create Table: CREATE TABLE `gameobject_template` (
  `entry` int unsigned NOT NULL DEFAULT '0',
  `type` tinyint unsigned NOT NULL DEFAULT '0',
  `displayId` int unsigned NOT NULL DEFAULT '0',
  `name` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `IconName` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `castBarCaption` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `unk1` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `size` float NOT NULL DEFAULT '1',
  `Data0` int unsigned NOT NULL DEFAULT '0',
  `Data1` int NOT NULL DEFAULT '0',
  `Data2` int unsigned NOT NULL DEFAULT '0',
  `Data3` int unsigned NOT NULL DEFAULT '0',
  `Data4` int unsigned NOT NULL DEFAULT '0',
  `Data5` int unsigned NOT NULL DEFAULT '0',
  `Data6` int NOT NULL DEFAULT '0',
  `Data7` int unsigned NOT NULL DEFAULT '0',
  `Data8` int unsigned NOT NULL DEFAULT '0',
  `Data9` int unsigned NOT NULL DEFAULT '0',
  `Data10` int unsigned NOT NULL DEFAULT '0',
  `Data11` int unsigned NOT NULL DEFAULT '0',
  `Data12` int unsigned NOT NULL DEFAULT '0',
  `Data13` int unsigned NOT NULL DEFAULT '0',
  `Data14` int unsigned NOT NULL DEFAULT '0',
  `Data15` int unsigned NOT NULL DEFAULT '0',
  `Data16` int unsigned NOT NULL DEFAULT '0',
  `Data17` int unsigned NOT NULL DEFAULT '0',
  `Data18` int unsigned NOT NULL DEFAULT '0',
  `Data19` int unsigned NOT NULL DEFAULT '0',
  `Data20` int unsigned NOT NULL DEFAULT '0',
  `Data21` int unsigned NOT NULL DEFAULT '0',
  `Data22` int unsigned NOT NULL DEFAULT '0',
  `Data23` int unsigned NOT NULL DEFAULT '0',
  `AIName` char(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `ScriptName` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `VerifiedBuild` int DEFAULT NULL,
  PRIMARY KEY (`entry`),
  KEY `idx_name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Gameobject System'

---

## creature_loot_template

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
Entry | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
Item | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
Reference | int | NULL | NO | PRI | 0 |  | select,insert,update,references | 
Chance | float | NULL | NO |  | 100 |  | select,insert,update,references | 
QuestRequired | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
LootMode | smallint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
GroupId | tinyint unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
MinCount | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
MaxCount | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
Comment | varchar(255) | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: creature_loot_template
Create Table: CREATE TABLE `creature_loot_template` (
  `Entry` int unsigned NOT NULL DEFAULT '0',
  `Item` int unsigned NOT NULL DEFAULT '0',
  `Reference` int NOT NULL DEFAULT '0',
  `Chance` float NOT NULL DEFAULT '100',
  `QuestRequired` tinyint NOT NULL DEFAULT '0',
  `LootMode` smallint unsigned NOT NULL DEFAULT '1',
  `GroupId` tinyint unsigned NOT NULL DEFAULT '0',
  `MinCount` tinyint unsigned NOT NULL DEFAULT '1',
  `MaxCount` tinyint unsigned NOT NULL DEFAULT '1',
  `Comment` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`Entry`,`Item`,`Reference`,`GroupId`) USING BTREE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Loot System'

---

## reference_loot_template

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
Entry | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
Item | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
Reference | int | NULL | NO |  | 0 |  | select,insert,update,references | 
Chance | float | NULL | NO |  | 100 |  | select,insert,update,references | 
QuestRequired | tinyint | NULL | NO |  | 0 |  | select,insert,update,references | 
LootMode | smallint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
GroupId | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
MinCount | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
MaxCount | tinyint unsigned | NULL | NO |  | 1 |  | select,insert,update,references | 
Comment | varchar(255) | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: reference_loot_template
Create Table: CREATE TABLE `reference_loot_template` (
  `Entry` int unsigned NOT NULL DEFAULT '0',
  `Item` int unsigned NOT NULL DEFAULT '0',
  `Reference` int NOT NULL DEFAULT '0',
  `Chance` float NOT NULL DEFAULT '100',
  `QuestRequired` tinyint NOT NULL DEFAULT '0',
  `LootMode` smallint unsigned NOT NULL DEFAULT '1',
  `GroupId` tinyint unsigned NOT NULL DEFAULT '0',
  `MinCount` tinyint unsigned NOT NULL DEFAULT '1',
  `MaxCount` tinyint unsigned NOT NULL DEFAULT '1',
  `Comment` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`Entry`,`Item`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Loot System'

---

## npc_text

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
ID | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
text0_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text0_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID0 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang0 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability0 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em0_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em0_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em0_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em0_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em0_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em0_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text1_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text1_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID1 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang1 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability1 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em1_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em1_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em1_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em1_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em1_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em1_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text2_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text2_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID2 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang2 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability2 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em2_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em2_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em2_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em2_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em2_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em2_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text3_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text3_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID3 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang3 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability3 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em3_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em3_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em3_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em3_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em3_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em3_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text4_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text4_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID4 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang4 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability4 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em4_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em4_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em4_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em4_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em4_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em4_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text5_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text5_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID5 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang5 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability5 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em5_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em5_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em5_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em5_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em5_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em5_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text6_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text6_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID6 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang6 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability6 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em6_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em6_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em6_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em6_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em6_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em6_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
text7_0 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
text7_1 | longtext | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BroadcastTextID7 | int | NULL | NO |  | 0 |  | select,insert,update,references | 
lang7 | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
Probability7 | float | NULL | NO |  | 0 |  | select,insert,update,references | 
em7_0 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em7_1 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em7_2 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em7_3 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em7_4 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
em7_5 | smallint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
VerifiedBuild | int | NULL | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: npc_text
Create Table: CREATE TABLE `npc_text` (
  `ID` int unsigned NOT NULL DEFAULT '0',
  `text0_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text0_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID0` int NOT NULL DEFAULT '0',
  `lang0` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability0` float NOT NULL DEFAULT '0',
  `em0_0` smallint unsigned NOT NULL DEFAULT '0',
  `em0_1` smallint unsigned NOT NULL DEFAULT '0',
  `em0_2` smallint unsigned NOT NULL DEFAULT '0',
  `em0_3` smallint unsigned NOT NULL DEFAULT '0',
  `em0_4` smallint unsigned NOT NULL DEFAULT '0',
  `em0_5` smallint unsigned NOT NULL DEFAULT '0',
  `text1_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text1_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID1` int NOT NULL DEFAULT '0',
  `lang1` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability1` float NOT NULL DEFAULT '0',
  `em1_0` smallint unsigned NOT NULL DEFAULT '0',
  `em1_1` smallint unsigned NOT NULL DEFAULT '0',
  `em1_2` smallint unsigned NOT NULL DEFAULT '0',
  `em1_3` smallint unsigned NOT NULL DEFAULT '0',
  `em1_4` smallint unsigned NOT NULL DEFAULT '0',
  `em1_5` smallint unsigned NOT NULL DEFAULT '0',
  `text2_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text2_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID2` int NOT NULL DEFAULT '0',
  `lang2` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability2` float NOT NULL DEFAULT '0',
  `em2_0` smallint unsigned NOT NULL DEFAULT '0',
  `em2_1` smallint unsigned NOT NULL DEFAULT '0',
  `em2_2` smallint unsigned NOT NULL DEFAULT '0',
  `em2_3` smallint unsigned NOT NULL DEFAULT '0',
  `em2_4` smallint unsigned NOT NULL DEFAULT '0',
  `em2_5` smallint unsigned NOT NULL DEFAULT '0',
  `text3_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text3_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID3` int NOT NULL DEFAULT '0',
  `lang3` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability3` float NOT NULL DEFAULT '0',
  `em3_0` smallint unsigned NOT NULL DEFAULT '0',
  `em3_1` smallint unsigned NOT NULL DEFAULT '0',
  `em3_2` smallint unsigned NOT NULL DEFAULT '0',
  `em3_3` smallint unsigned NOT NULL DEFAULT '0',
  `em3_4` smallint unsigned NOT NULL DEFAULT '0',
  `em3_5` smallint unsigned NOT NULL DEFAULT '0',
  `text4_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text4_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID4` int NOT NULL DEFAULT '0',
  `lang4` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability4` float NOT NULL DEFAULT '0',
  `em4_0` smallint unsigned NOT NULL DEFAULT '0',
  `em4_1` smallint unsigned NOT NULL DEFAULT '0',
  `em4_2` smallint unsigned NOT NULL DEFAULT '0',
  `em4_3` smallint unsigned NOT NULL DEFAULT '0',
  `em4_4` smallint unsigned NOT NULL DEFAULT '0',
  `em4_5` smallint unsigned NOT NULL DEFAULT '0',
  `text5_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text5_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID5` int NOT NULL DEFAULT '0',
  `lang5` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability5` float NOT NULL DEFAULT '0',
  `em5_0` smallint unsigned NOT NULL DEFAULT '0',
  `em5_1` smallint unsigned NOT NULL DEFAULT '0',
  `em5_2` smallint unsigned NOT NULL DEFAULT '0',
  `em5_3` smallint unsigned NOT NULL DEFAULT '0',
  `em5_4` smallint unsigned NOT NULL DEFAULT '0',
  `em5_5` smallint unsigned NOT NULL DEFAULT '0',
  `text6_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text6_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID6` int NOT NULL DEFAULT '0',
  `lang6` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability6` float NOT NULL DEFAULT '0',
  `em6_0` smallint unsigned NOT NULL DEFAULT '0',
  `em6_1` smallint unsigned NOT NULL DEFAULT '0',
  `em6_2` smallint unsigned NOT NULL DEFAULT '0',
  `em6_3` smallint unsigned NOT NULL DEFAULT '0',
  `em6_4` smallint unsigned NOT NULL DEFAULT '0',
  `em6_5` smallint unsigned NOT NULL DEFAULT '0',
  `text7_0` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `text7_1` longtext CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BroadcastTextID7` int NOT NULL DEFAULT '0',
  `lang7` tinyint unsigned NOT NULL DEFAULT '0',
  `Probability7` float NOT NULL DEFAULT '0',
  `em7_0` smallint unsigned NOT NULL DEFAULT '0',
  `em7_1` smallint unsigned NOT NULL DEFAULT '0',
  `em7_2` smallint unsigned NOT NULL DEFAULT '0',
  `em7_3` smallint unsigned NOT NULL DEFAULT '0',
  `em7_4` smallint unsigned NOT NULL DEFAULT '0',
  `em7_5` smallint unsigned NOT NULL DEFAULT '0',
  `VerifiedBuild` int DEFAULT NULL,
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci

---

## gossip_menu

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
MenuID | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
TextID | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: gossip_menu
Create Table: CREATE TABLE `gossip_menu` (
  `MenuID` int unsigned NOT NULL DEFAULT '0',
  `TextID` int unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`MenuID`,`TextID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci

---

## gossip_menu_option

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
MenuID | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
OptionID | smallint unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
OptionIcon | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
OptionText | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
OptionBroadcastTextID | int | NULL | NO |  | 0 |  | select,insert,update,references | 
OptionType | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
OptionNpcFlag | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ActionMenuID | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ActionPoiID | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
BoxCoded | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
BoxMoney | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
BoxText | text | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 
BoxBroadcastTextID | int | NULL | NO |  | 0 |  | select,insert,update,references | 
VerifiedBuild | int | NULL | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: gossip_menu_option
Create Table: CREATE TABLE `gossip_menu_option` (
  `MenuID` int unsigned NOT NULL DEFAULT '0',
  `OptionID` smallint unsigned NOT NULL DEFAULT '0',
  `OptionIcon` int unsigned NOT NULL DEFAULT '0',
  `OptionText` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `OptionBroadcastTextID` int NOT NULL DEFAULT '0',
  `OptionType` tinyint unsigned NOT NULL DEFAULT '0',
  `OptionNpcFlag` int unsigned NOT NULL DEFAULT '0',
  `ActionMenuID` int unsigned NOT NULL DEFAULT '0',
  `ActionPoiID` int unsigned NOT NULL DEFAULT '0',
  `BoxCoded` tinyint unsigned NOT NULL DEFAULT '0',
  `BoxMoney` int unsigned NOT NULL DEFAULT '0',
  `BoxText` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  `BoxBroadcastTextID` int NOT NULL DEFAULT '0',
  `VerifiedBuild` int DEFAULT NULL,
  PRIMARY KEY (`MenuID`,`OptionID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci

---

## conditions

### Columnas (SHOW FULL COLUMNS)
Field | Type | Collation | Null | Key | Default | Extra | Privileges | Comment
---|---|---|---|---|---|---|---|---
SourceTypeOrReferenceId | int | NULL | NO | PRI | 0 |  | select,insert,update,references | 
SourceGroup | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
SourceEntry | int | NULL | NO | PRI | 0 |  | select,insert,update,references | 
SourceId | int | NULL | NO | PRI | 0 |  | select,insert,update,references | 
ElseGroup | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
ConditionTypeOrReference | int | NULL | NO | PRI | 0 |  | select,insert,update,references | 
ConditionTarget | tinyint unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
ConditionValue1 | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
ConditionValue2 | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
ConditionValue3 | int unsigned | NULL | NO | PRI | 0 |  | select,insert,update,references | 
NegativeCondition | tinyint unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ErrorType | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ErrorTextId | int unsigned | NULL | NO |  | 0 |  | select,insert,update,references | 
ScriptName | char(64) | utf8mb4_unicode_ci | NO |  |  |  | select,insert,update,references | 
Comment | varchar(255) | utf8mb4_unicode_ci | YES |  | NULL |  | select,insert,update,references | 

### DDL (SHOW CREATE TABLE)
*************************** 1. row ***************************
       Table: conditions
Create Table: CREATE TABLE `conditions` (
  `SourceTypeOrReferenceId` int NOT NULL DEFAULT '0',
  `SourceGroup` int unsigned NOT NULL DEFAULT '0',
  `SourceEntry` int NOT NULL DEFAULT '0',
  `SourceId` int NOT NULL DEFAULT '0',
  `ElseGroup` int unsigned NOT NULL DEFAULT '0',
  `ConditionTypeOrReference` int NOT NULL DEFAULT '0',
  `ConditionTarget` tinyint unsigned NOT NULL DEFAULT '0',
  `ConditionValue1` int unsigned NOT NULL DEFAULT '0',
  `ConditionValue2` int unsigned NOT NULL DEFAULT '0',
  `ConditionValue3` int unsigned NOT NULL DEFAULT '0',
  `NegativeCondition` tinyint unsigned NOT NULL DEFAULT '0',
  `ErrorType` int unsigned NOT NULL DEFAULT '0',
  `ErrorTextId` int unsigned NOT NULL DEFAULT '0',
  `ScriptName` char(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT '',
  `Comment` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`SourceTypeOrReferenceId`,`SourceGroup`,`SourceEntry`,`SourceId`,`ElseGroup`,`ConditionTypeOrReference`,`ConditionTarget`,`ConditionValue1`,`ConditionValue2`,`ConditionValue3`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='Condition System'

---

