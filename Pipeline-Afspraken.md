## Algemeen
### Programma's en Applicaties
* Unreal Engine 5.3.2
* Sourcetree (windows gebruikers)
* Gitkraken (linux gebruikers)
* Trello
* Blender
* Substance Painter

## Naming Conventions
### Developers
feature branches: feature / <Naam> / <FeatureNaam>
UI branches: UI/<Naam>/<UINaam>
VFX: VFX/<Naam>/<VFXNaam>


De workflow is: 

Developer maakt een branch aan genaamd feature/<Naam>/<FeatureNaam> 

Developer werkt aan de gekozen to-do en commit tussendoor regelmatig via sourcetree/gitkraken 

Als het klaar is, maakt de developer een merge request aan op github 

De 2 andere developers die niet aan deze code hebben gewerkt kijken het na 

Het wordt gemerged als er geen feedback meer is 

Artists 

De models worden gemaakt in Blender. Nadat een model afgerond is zal deze gecontroleerd worden door de andere twee artists. Na dat het model is goedgekeurd door het art team zullen we texturen in Substance Painter. Na deze stap zal het art team het weer controleren. We werken in Unreal Engine 5 dus de laatste stap is om alles te importeren in UE5 en de laatste paar instellingen goed te zetten. Dit zal dan nog voor een laatste keer gecontroleerd worden. 

Dus de workflow is: 

Blender 

Substance Painter 

Unreal Engine 5 