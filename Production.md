This specification concerns provisional production management. It permits to user to define his campaign objectives on wanted support. These informations are used as references throughout the year to give a position to farmer on technical and economical plans. Provisional production management defines for a given campaign:
* Supports and crop rotation
* Yield objectives
* Budget

## Supports

## Budget
The provisional budget aims to give the economical point of reference to the farmer.
It must permit to define, at the beginning or during the campaign, all the expected expenses and revenues for a given production.

## Types
Production types sets user on rails. It permits to define which support type are expected for a given production type. Example :
```gv
digraph productions {
  rankdir=BT;
  AnimalGroupProduction -> Production;
  CattleProduction -> AnimalGroupProduction;
  FishProduction -> AnimalGroupProduction;
  PlantProduction -> Production;
  MarketGardeningProduction -> PlantProduction;
  TransformationProduction -> Production;
  WineProduction -> TransformationProduction;
}
```

```dot
digraph productions {
  rankdir=BT;
  AnimalGroupProduction -> Production;
  CattleProduction -> AnimalGroupProduction;
  FishProduction -> AnimalGroupProduction;
  PlantProduction -> Production;
  MarketGardeningProduction -> PlantProduction;
  TransformationProduction -> Production;
  WineProduction -> TransformationProduction;
}
```

<graphviz border='frame' format='svg' caption='Types de production'>
digraph productions {
  rankdir=BT

  AnimalGroupProduction -> Production
    CattleProduction -> AnimalGroupProduction
    FishProduction -> AnimalGroupProduction
  PlantProduction -> Production
    MarketGardeningProduction -> PlantProduction
  TransformationProduction -> Production
    WineProduction -> TransformationProduction
}
</graphviz>
