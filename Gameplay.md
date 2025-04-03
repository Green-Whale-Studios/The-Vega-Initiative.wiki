# Backstory
You are colonising a dusty planet in the Vega star system.

# Objects
## Primary Types
* [object] - an object that people can't walk through.
* [home] - a building where people can live
* [workplace] - a building where people can work
* [entertainment] - a building where people can be entertained
* [mine] - a [workplace] that can obtain primary resources
* [factory] - a [workplace] that can convert primary resources to secondary resources
## Secondary Types
### Homes
* Basic Shelter - can hold 1 person for 1 day
* Advanced Shelter - can hold 3 people for 14 days
* Small Apartments - can hold 15 people for 60 days
### Workplaces
* Sand Pit - a [mine]
* Basic Mine - a [mine]
* Advanced Mine - a [mine]
* Robot Mine - a [mine]
* Factory - a [factory]
* Advanced Factory - a [factory] that produces rarer materials
* Oil Well - a [mine] that can only produce Oil
* Oil Refinery - a [factory] that converts Oil to Gasoline
### Entertainment
* N/A
### Roads
* Sand Road - a very slow road
* Tarmac Road - quite a fast road
* Maglev Road - a very fast road
### Objects
* Sand Pile - a very basic wall

# Resources
## Primary Resources
Primary resources can be obtained directly from sources. They are crucial for surviving.

### Sand
You're in a desert. Quite easy to get.
**Rarity:** Common
**Requires:** Nothing

**Crafting:** 
* Sand + Sulphur -> Concrete

**Building:** 
* 1x Sand -> Sand Pile [object]
* 1x Sand -> Sand Road [road]
* 5x Sand -> Sand Pit [mine]
* 10x Sand -> Basic Shelter [home]

### Sulphur
Yes, we use the old spelling.
**Rarity:** Common
**Requires:** Nothing

**Crafting:**
* Sand + Sulphur -> Concrete

**Building:**
* N/A

### Iron
Valuable metal.
**Rarity:** Uncommon
**Requires:** [mine]

**Crafting:** 
* N/A

**Building:**
* 2x Iron -> Basic Mine [mine]
* 10x Iron -> Advanced Shelter [home]
* 50x Iron -> Oil Well [mine]
* 50x Iron -> Oil Refinery [workplace]

### Copper
Metal.
**Rarity:** Rare
**Requires:** [mine]

**Crafting:**
* N/A

**Building:**
* 2x Copper -> Advanced Mine [mine]

### Silicon
Important for computers.
**Rarity:** Rare
**Requires:** [mine] of Advanced Tier or above

**Crafting:**
* Silicon + Copper -> Circuit Board

**Building:**
* N/A

### Oil
Needed to power vehicles.
**Rarity:** Epic
**Requires:** Oil Well [mine]

**Crafting:**
* Oil -> Gasoline (requires Oil Refinery)

**Building:**
* N/A

## Secondary Materials
Must be converted from Primary Materials in a [factory].

### Gasoline
**Rarity:** Legendary
**Requires:** Oil Refinery [factory]

**Producing:**
* Oil -> Gasoline (requires Oil Refinery)

**Crafting:**
* N/A

**Building:**
* N/A

### Circuit Board
**Rarity:** Epic
**Requires:** Advanced Factory

**Producing:**
* Silicon + Copper -> Circuit Board

**Crafting:**
* N/A

**Building:**
* 20x Circuit Board + 50x Iron + 50x Copper -> Robot Mine [mine]

### Concrete
**Rarity:** Rare
**Requires:** Nothing

**Producing:**
* Sand + Sulphur -> Concrete

**Crafting:**
* N/A

**Building:**
* Concrete -> Tarmac Road [road]
* 10x Concrete + 10x Iron -> Small Apartments [home]
* 20x Concrete + 5x Circuit Board -> Maglev Road [road]