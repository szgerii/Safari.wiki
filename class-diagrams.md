---
title: Osztálydiagramok
---
# Osztálydiagramok

## Játékmodel, pályakezelés és perzisztencia

```plantuml
@startuml

skinparam classAttributeIconSize 0

class CameraController<GameObject> {
    - moving: bool
    - target: Vector2
    - location: Vector2

    + Update(gameTime: GameTime) : void <<override>>
    + MoveToLocation: Vector2) : void
    
    {method} <<property>>
    + Location(): Vector2
}

class GameModel {
    - parkName: string
    - funds: int
    - entities: List<Entity>
    - difficulty: GameDifficulty
    - currentTime: float
    - simulationSpeed: int
    - victoryTimer; float
    - tourPrice: int
    - cameraController: CameraController
    - level: Level
    
    + GameModel(parkName: string, gameDifficulty: GameDifficulty)

    {method}<<property>>
    + ParkName(): string
    + Funds(): int
    + Entities(): List<Entity>
    + Difficulty(): GameDifficulty
    + CurrentTime(): float
    + SimulationSpeed(): int
    + VictoryTimer(): float
    + TourPrice(): int
    + CameraController(): CameraController
    + Level(): Level
    + CarnivoreCount(): int
    + HerbivoreCount(): int
    + TouristCount(): int
    + JeepCount(): int
    + RangerCount(): int
    + Rating(): float
}

class GameScene<Scene> {
    - model: GameModel
    - {static} active: GameScene
    - paused: bool

    + GameScene()
    + Load(): void <<override>>
    + Unload(): void <<override>>
    + Update(gameTime: GameTime): void <<override>>
    + Draw(gameTime: GameTime): void <<override>>
    + AddObject(gameObject: GameObject): void <<override>>
    + ShowPauseMenu(): void
    + HidePauseMenu(): void
    + Exit(): void
    
    {method}<<property>>
    + Model(): GameModel
    + {static} active: GameScene
}

GameModel "-cameraController" *-- CameraController
GameModel "-level" *-- Level
Level "-roadNetwork" *-- RoadNetwork
Level "-lightManager" *-- LightManager
GameModel -up-* "-model" GameScene

class Level <GameObject> {
    - background: Texture2D
    - tileSize: int
    - mapWidth: int
    - mapHeight: int
    - tiles: Tile[,]
    - roadNetwork: RoadNetwork
    - lightManager: LightManager
    
    + Level(tileSize, width, height: int)
    + SetTile(x, y: int, tile: Tile): void
    + GetTile(x, y: int): Tile
    + Draw(gameTime: GameTime) : void <<override>>
    + Update(gameTime: GameTime) : void <<override>>
    
    {method}<<property>>
    + TileSize(): int
    + MapWidth(): int
    + MapHeight(): int
    + RoadNetwork(): RoadNetwork
    + LightManager(): LightManager
}

abstract class Tile {
    - x, y: int
    - lightRange: int
    - isFoodSource, isWaterSource: bool
    - texture: Texture2D
    
    + Update(gameTime: GameTime): void
    + UpdateYSortOffset(): void
    
    {method}<<property>>
    + LightRange(): int
    + Texture() : Texture2D
    + IsFoodSource(): bool
    + IsWaterSource(): bool
}

class Water {
    + Lake()
}

class Grass {
    + Grass()
}

class Bush {
    + Bush()
}

class WideBush {
    + WideBush()
}

class Fence {
    + Fence()
}

class Tree {
    - type: TreeType

    + Tree()
    
    +{method}<<property>>
    + Type: TreeType
}

enum TreeType {
    Digitata,
    Grandideri,
    ShortGrandideri,
    Gregorii,
    Rubrostipa,
    Suarazensis,
    Za
}
Tree --> TreeType

class Road {
    + Road()
    + Update(gameTime: GameTime): void <<override>>
}

class AutoTile {
    - tileSize: int
    - hasDiagonalTiling: bool
    - needsUpdate: bool
    
    + AutoTile(atlasText: Texture2D)
    + Update(gameTime: GameTime): void <<override>>
    + UpdateTexture(): void
    + UpdateYSortOffset(): void <<override>>
    
    
    {method}<<property>>
    + TileSize: int
    + HasDiagonalTiling: bool
    + NeedsUpdate: bool
}

class RoadNetwork {
    - width, height : int
    - network: int[,]
    - entrance: Vector2
    - exit: Vector2

    + RoadNetwork(width: int, height: int)
    + GetRandomRoute(from: Vector2, to: Vector2): List<Vector2>
    + SetRoad(position: Vector2, value: bool)
    + GetRoad(position: Vector2): bool
    
    {method}<<property>>
    + Entrance(): Vector2
    + Exit(): Vector2
}

class LightManager <IPostProcessPass> {
    - width,height,tileSize: int
    - lightMap: int[,]
    
    + LightManager(width, height, tileSize: int)
    + PreDraw(gameTime: GameTime): void <<override>>
    + AddLightSource(x, y, range): void
    + RemoveLightSource(x, y, range): void
    + CheckLight(x, y): bool
}

AutoTile --|> Tile
Road --|> AutoTile
Water --|> AutoTile
Grass --|> AutoTile
Fence --|> AutoTile
Bush --|> Tile
WideBush --|> Tile
Tree --|> Tile

Level "-tiles" *-- Tile

class MapBuilder {
    + static DumpMap(Level level)
    + static BuildStartingMap(Level level)
}
MapBuilder --> Level

class PaletteItem {
    - variantChoice: int
    - variantCount: int
    - prepareNextInstance: Func<int, Tile>
    
    + PaletteItem(prepareNextInstance: Func<int, Tile>, variantCount: int)
    + PrepareNext(): void
    + SelectNext(): void
    + SelectPrev(): void
    
    {method}<<property>>
    + Instance(): Tile
    + VariantCount(): int
    + VariantChoice(): int
}

class ConstructionHelperCmp <Component, IUpdatable> {
    - width, height: int
    - mapStatus: bool[,]
    - palette: PaletteItem[]
    - selectedIndex: int
    - unbreakable: List<Point>
    
    + ConstructionHelper(width: int, height: int)
    + Load(): void <<override>>
    + Update(gameTime: GameTime): void <<override>>
    + CanBuild(p: Point, tile: Tile): bool
    + SelectNext(): void
    + SelectPrev(): void
    + InstaBuild(p: Point, tile: Tile): void
    + BuildCurrent(p: Point): void
    + Demolish(p: Point): void
    
    {method}<<property>>
    + Palette(): PaletteItem[]
    + SelectedIndex(): int
}

Level "-constructionHelperCmp" *-- ConstructionHelperCmp
ConstructionHelperCmp "-palette" *-- PaletteItem

class EntityBoundsManager {
    - static quadTree: QuadTree<Entity>
    
    + {static} Init(mapBounds: Vectangle): void
    + {static} CleanUp(): void
    + {static} AddEntity(entity: Entity): void
    + {static} RemoveEntity(entity: Entity): void
    + {static} GetEntitiesInArea(area: Vectangle): List<Entity>
}

class GameModelPersistence {
    - parkName: string
    - saves: List<SafariSaveHead>

    + GameModelPersistence(parkName: string)

    + Load(slot: int): bool
    + Save(model: GameModel): void
    + {static} IsNameAvailable(parkName: string): void
    + {static} ListExistingParkNames(): List<string>
    
    {method} <<Property>>
    + Saves(): List<SafariSaveHead>
}

class SafariSaveHead {
    - gameCoreSerialized: string
    - metadata: SaveMetadata
    - saveNodes: List<SafariSaveNode>
    - staticNodes: List<SafariSaveStaticNode>
    
    + SafariSaveHead(gameCoreSerialized: string, metadata: SaveMetadata, saveNodes: List<SafariSaveNode>, staticNodes: List<SafariSaveStaticNode>)
    
    {method} <<Property>>
    + GameCoreSerialized(): string
    + Metadata(): SaveMetadata
    + SaveNodes(): List<SafariSaveNode>
    + StaticNodes(): List<SafariSaveStaticNode>
}

class SaveMetadata {
    - creationDate: DateTime
    - parkName: string
    - playTime: Timespan
    - inGameDate: DateTime
    - gameAlreadyWon: bool
    
    + SaveMetadata(creationDate: DateTime, parkName: string, playTime: Timespan, inGameDate: DateTime, gameAlreadyWon: bool)
    
    {method} <<Property>>
    + CreationDate(): DateTime
    + ParkName(): string
    + PlayTime(): Timespan
    + InGameDate(): DateTime
    + GameAlreadyWon(): bool
}

class SafariSaveNode {
    - fullTypeName: string
    - gameObjectSerialized: string
    - gameObjectID: int
    - refs: List<SafariSaveRefNode>
    
    + SafariSaveNode(fullTypeName: string, gameObjectSerialized: string, gameObjectID: int, refs: List<SafariSaveRefNode>)
    
    {method} <<Property>>
    + FullTypeName(): string
    + GameObjectSerialized(): string
    + GameObjectID(): int
    + Refs(): List<SafariSaveRefNode>
}

class SafariSaveRefNode {
    - name: string
    - contentSerialized: string
    
    + SafariSaveRefNode(name: string, contentSerialized: string)
    
    {method} <<Property>>
    + Name(): string
    + ContentSerialized(): string
}

class SafariSaveStaticNode {
    - fullTypeName: string
    - props: List<SafariSaveStaticProp>
    - refs: List<SafariSaveRefNode>
    
    + SafariSaveStaticNode(fullTypeName: string, props: List<SafariSaveStaticProp>, refs: List<SafariSaveRefNode>)
    
    {method} <<Property>>
    + FullTypeName(): string
    + Props(): List<SafariSaveStaticProp>
    + Refs(): List<SafariSaveRefNode>
}

class SafariSaveStaticProp {
    - fullTypeName: string
    - propName: string
    - isProp: bool
    - propSerialized: string
    
    + SafariSaveStaticProp(fullTypeName: string, propName; string, isProp: bool, propSerialized: string)
    
    + FullTypeName: string
    + PropName: string
    + IsProp: string
    + PropSerialzed: string
}

GameModelPersistence --> GameModel
GameModelPersistence "-saves" *-- SafariSaveHead
SafariSaveHead "-metadata" *-- SaveMetadata
SafariSaveHead "-saveNodes" *-- SafariSaveNode
SafariSaveHead "-staticNodes" *-- SafariSaveStaticNode
SafariSaveNode "-refs" *-- SafariSaveRefNode
SafariSaveStaticNode "-refs" *-- SafariSaveRefNode
SafariSaveStaticNode "-props" *-- SafariSaveStaticProp

@enduml
```

## Parkökoszisztéma

```plantuml
@startuml

skinparam classAttributeIconSize 0

together {
    class Ranger
    class Poacher
}

together {
    class Animal
    class Gender
    class AnimalSpecies
    class AnimalGroup
    class AnimalGroupState
    class Elephant
    class Zebra
    class Giraffe
    class Lion
    class Tiger
    class TigerWhite
}

together {
    class Tourist
    class Jeep
    class JeepState
}

Entity o-up- "- navCmp" NavigationCmp
AnimalGroup::members *-- "- members 1..*" Animal
Animal::group --> "- group" AnimalGroup
Animal::gender o-- "- gender" Gender
Animal::species o-up- "- species" AnimalSpecies
Animal::State --> AnimalGroupState
AnimalGroup::state o-up- "- state" AnimalGroupState
Poacher::stateMachine --> PoacherState
Poacher::caughtAnimal o-- "- caughtAnimal 0..1" Animal
Ranger::targetSpecies o-- "- targetSpecies 0..1" AnimalSpecies
Ranger::stateMachine --> RangerState
Jeep::occupants o-- "- occupants 0..4" Tourist 
Jeep::stateMachine o-- "- state" JeepState
Tourist::stateMachine --> TouristState

abstract class Entity<GameObject> {
    - displayName: string
    - navCmp: NavigationCmp
    - sightDistance: float
    - reachDistance: float
    - visibleAtNight: bool
    - isDead: bool
    - isBeingInspected: bool
    
    + {static} GetEntityOnMouse(): Entity
    + Entity(pos: Vector2)
    + UpdateBounds(): void
    + Die(): void
    + CanSee(pos: Vector2): bool
    + CanReach(pos: Vector2): bool
    + GetEntitiesInSight(): List<Entity>
    + GetEntitiesInReach(): List<Entity>
    + GetTilesInSight(): List<Tile>
    + GetTilesInReach(): List<Tile>

    {method} <<property>>
    + DisplayName(): string
    + Bounds(): Vectangle
    + SightArea(): Vectangle
    + ReachArea(): Vectangle
    + VisibleAtNight(): bool
    + IsDead(): bool
    + IsBeingInspected(): bool
    
    {method} <<event>>
    + Died(): EventHandler
}

class NavigationCmp<Component, IUpdatable> {
    - targetPosition: Vector2?
    - targetObject: GameObject?
    - moving: bool
    - stopOnTargetReached: bool
    - speed: float
    - accountForBounds: bool
    
    + NavigationCmp()
    + SetTarget(pos: Vector2): void
    + SetTarget(obj: GameObject): void

    {method} <<event>>
    + ReachedTarget: EventHandler
    + TargetInSight: EventHandler
    
    {method} <<property>>
    + Speed(): float
    + AccountForBounds(): bool
    + Target(): Vector2
    + TargetObject(): GameObject?
    + TargetPosition(): Vector2?
    + Moving(): bool
    + StopOnTargetReached(): bool
}

abstract class Animal extends Entity {
    + INITIAL_HUNGER_THRESHOLD: float
    + INITIAL_THIRST_THRESHOLD: float
    - hungerLevel: float
    - hungerDecay: float
    - thirstLevel: float
    - thirstDecay: float
    - group: AnimalGroup
    - gender: Gender
    - species: AnimalSpecies {abstract}
    - birthTime: DateTime
    - lastMatingTime: DateTime
    - hasChip: bool
    
    + Animal(pos: Vector2) {abstract}
    + Feed(amount: int): void
    + Feed(gameTime: GameTime): void
    + Drink(amount: int): void
    + Drink(gameTime: GameTime): void
    + Sell(): void
    + Die(): void
    + Catch(): void
    + Release(releasePos: Vector2): void
    + Mate(): void
    + Update() <<override>>
    
    {method} <<property>>
    + Age(): int
    + IsCarnivorous(): bool
    + IsMature(): bool
    + CanMate(): bool
    + HasChip(): bool
    + Gender(): Gender
    + HungerLevel(): float
    + ThirstLevel(): flaot
    + HungerThreshold(): float
    + ThirstThreshold(): float
    + HungerDecay(): float
    + ThirstDecay(): float
    + IsHungry(): bool
    + IsThirsty(): bool
    + State(): AnimalGroupState
    + Group(): AnimalGroup
    
    {method} <<event>>
    + GotHungry(): EventHandler
    + GotThirsty(): EventHandler
    + Caught(): EventHandler
    + Mated(): EventHandler
}

enum Gender {
    Male
    Female
}

enum AnimalSpecies {
    Zebra
    Elephant
    Lion
    Tiger,
    TigerWhite,
    Giraffe
}

class AnimalGroup<GameObject> {
    + MAX_SIZE: int
    - members: List<Animal> {unique}
    - state: AnimalGroupState
    - knownFoodSpots: HashSet<Point>
    - knownWaterSpots: HashSet<Point>
    - stateMachine: StateMachineCmp<AnimalGroupState>
    - members: List<Animal>
    - huntTarget: Animal?
    - formationOffsets: Vector2[]
    
    + AnimalGroup(creator: Animal)
    + AddFoodSpot(pos: Point): void
    + AddWaterSpot(pos: Point): void
    + RemoveFoodSpot(pos: Point, skipCheck: bool): void
    + RemoveWaterSpot(pos: Point, skipCheck: bool): void
    + KnowsFoodSpot(pos: Point): bool
    + KnowsWaterSpot(pos: Point): bool
    + Leave(member: Animal): void
    + CanMergeWith(group: AnimalGroup): bool
    + MergeWith(group: AnimalGroup): void
    + OnHungryMember(alerter: Animal): void
    + OnThirstyMember(alerter: Animal): void
    + CanAnybodySee(pos: Vector2): bool
    + CanAnybodyReach(pos: Vector2): bool
    + CanEverybodySee(pos: Vector2): bool
    + CanEverybodyReach(pos: Vector2): bool
    - AddMember(animal: Animal): void
    - GetNearestFromList(spots: List<Point>, from: Vector2?, excludeList: ICollection<Vector2>?)
    - CalcFormationOffsets(): void

    {method} <<property>>
    + Size(): int
    + Members(): List<Animal>
    + State(): AnimalGroupState
    + Species(): AnimalSpecies
    + HuntTarget(): Animal?
    + HasHungryMember(): bool
    + HasThirstyMember(): bool
    
    
    {method}<<event>>
    + HungryMember(): EventHandler
    + ThirstyMember(): EventHandler
}

enum AnimalGroupState {
    Idle
    Wandering
    SeekingFood
    SeekingWater
    Feeding
    Drinking
}

class Zebra extends Animal {
    - displayName: string = "Zebra"
    - species: AnimalSpecies = Zebra
    
    + Zebra(pos: Vector2)
}

class Elephant extends Animal {
    - displayName: string = "Elephant"
    - species: AnimalSpecies = Elephant
    
    + Elephant(pos: Vector2)
}

class Lion extends Animal {
    - displayName: string = "Lion"
    - species: AnimalSpecies = Lion
    
    + Lion(pos: Vector2)
}

class Tiger extends Animal {
    - displayName: string = "Tiger"
    - species: AnimalSpecies = Tiger
    
    + Tiger(pos: Vector2)
}

class TigerWhite extends Animal {
    - displayName: string = "White Tiger"
    - species: AnimalSpecies = TigerWhite
}
class Giraffe extends Animal {
    - displayName: string = "Giraffe"
    - species: AnimalSpecies = Giraffe
}

enum PoacherState {
    Wandering,
    Chasing,
    Smuggling
}

class Poacher extends Entity {
    - SHOOT_CHANCE: int
    - displayName: string = "Poacher"
    - caughtAnimal: Animal?
    - chaseTarget: Animal?
    - isRevealed: bool
    - stateMachine: StateMachineCmp<PoacherState>
    
    + Poacher(pos: Vector2)
    + Reveal(): void
    + OnChaseTargetReached(sender: object, e: EventArgs): void
    + OnChaseTargetDied(sender: object, e: EventArgs): void
    - HideOnPreUpdate(sender: object, gt: GameTime): void
}

enum RangerState {
    Wandering,
    Chasing
}

class Ranger extends Entity {
    + SALARY: int
    + HUNT_COOLDOWN_HRS: int
    - displayName: string = "Ranger"
    - defaultTarget: AnimalSpecies? {static}
    - targetSpecies: AnimalSpecies?
    - chaseTarget: Entity?
    - lastSuccessfulHunt: DateTime
    - stateMachine: StateMachineCmp<RangerState>
    - lastSalaryMonth: int
    
    + Ranger(pos: Vector2)
    + {static} SalaryIfHiredNow(): int
    + Fire(): void
    + OnChaseTargetReached(sender: object, e: EventArgs): void
    + OnChaseTargetDied(sender: object, e: EventArgs): void
    - TryGetPaid(): void
    
    {method}<<property>>
    + DefaultTarget(): AnimalSpecies? {static}
    + TargetSpecies(): AnimalSpecies?
    + ChaseTarget(): Entity?
}

class Jeep extends Entity {
    + CAPACITY: int
    + STARTING_JEEPS: int
    + MAX_WAITING_HOURS: double
    - rentFee: int {static}
    - displayName: string = "Jeep"
    - occupants: List<Tourist> {unique}
    - garage: Queue<Jeep> {static} {unique}
    - state: JeepState
    - route: List<Point>
    - goal: Point
    - stateMachine: StateMachineCmp<JeepState>
 
    + Jeep(pos: Vector2)   
    + Init(): void {static}
    + Cleanup(): void {static}
    + SpawnJeep(): void {static}
    + RequestNextJeep(): void {static}
    + AddTourist(t: Tourist): bool
    + RemoveFirstTourist(): Tourist
    + StartTrip(): void
    - Kill(): void
    - UpdateSrcRect(): void
    
    {method}<<property>>
    + WaitingJeep(): Jeep? {static}
    + RentFee(): int {static}
    + GarageSpot(): Point {static}
    + PickUpSpot(): Point {static}
    + DropOffSpot(): Point {static}
    + State(): JeepState
    
    {method}<<event>>
    + JeepReadyToFill(): EventHandler
}

enum JeepState {
    Parking,
    Entering,
    WaitingForTourists,
    WaitingForNormalRoute,
    WaitingForReturnRoute,
    WaitingForEscapeRoute,
    FollowingRoute,
    Emptying,
    Canceling
}

class Tourist extends Entity {
    - recentRatings: double[] {static}
    - ratingCount: int {static}
    - displayName: string = "Tourist"
    - rating: float
    - jeepQueue: Queue<Tourist> {static} {unique}
    - vehicle: Jeep?
    - inQueue: bool
    - seenAnimals: HashSet<Animal>
    - stateMachine: StateMachineCmp<TouristState>
    
    + Tourist(pos: Vector2)
    + Arrive(): void
    + AddReview(review: double): void
    + LeaveJeep(): void
    + TourFinished(): void
    + TourFailed(): void
    + Pay(): void
    - OnReachedQueueSpot(sender: object, e: EventArgs): void
    - OnReadyToFill(sender: object, e: EventArgs): void
    - TryEntering(): void
    - GetQueueSpot(index: int): Vector2
    
    {method}<<property>>
    + RatingMemory(): int {static}
    + QueueLength(): int {static}
    + QueueOffset(): float {static}
    + AvgRating(): double {static}
    + SpawnRate(): double {static}
    + Vehicle(): Jeep?
    + Rating(): float
    
    {method}<<event>>
    SawAnimal(): EventHandler<SawAnimalEventArgs>
    JeepAvailable(): EventHandler<JeepAvailableEventArgs>
}

enum TouristState {
    Entering,
    Leaving,
    InQueue,
    InJeep
}

@enduml
```

## Menürendszer

```plantuml
@startuml
skinparam classAttributeIconSize 0


MainMenu -left-|> MenuScene
SettingsMenu -right-|> MenuScene
LoadGameMenu -down-|> MenuScene
NewGameMenu -down-|> MenuScene
LoadingScene -up-|> MenuScene
ShopMenu o-- "1..n" CategoryMenu
EntityManager o-- "1" DefaultAnimalSelectorPopup

enum GameDifficulty{
    Easy
    Medium
    Hard
}

abstract class MenuScene<Scene>{
    + Draw(gameTime: GameTime): void <<override>>
    + Update(gameTime: GameTime): void <<override>>
    + Load(): void <<override>>
    + Unload(): void <<override>>
    + ConstructUI(): void
    + DestroyUI(): void
}

class MainMenu <<Singleton>>{
    - NewGameButton: GeonBit.UI.Button
    - ContinueGameButton: GeonBit.UI.Button
    - LoadGameButton: GeonBit.UI.Button
    - SettingsButton: GeonBit.UI.Button
    - ExitButton: GeonBit.UI.Button
    
    -ContinueGame(): void
    -ExitGame(): void
    
    + NewGamePressed(entity: GeonBit.UI.Entity): void
    + ContinueGamePressed(entity: GeonBit.UI.Entity): void
    + LoadGamePressed(entity: GeonBit.UI.Entity): void
    + SettingsPressed(entity: GeonBit.UI.Entity): void
    + ExitPressed(entity: GeonBit.UI.Entity): void
}

class SettingsMenu <<Singleton>>{
    - SaveButton: GeonBit.UI.Button
    - DiscardButton: GeonBit.UI.Button
    - MenuButton: GeonBit.UI.Buttton
    - SaveChanges(): void
    
    - saveChangesButtonClicked(entity: GeonBit.UI.Entity): void
    - discardChangesButtonClickedentity: GeonBit.UI.Entity): void
    - menuChangesButtonClickedentity: GeonBit.UI.Entity): void
}

class LoadGameMenu <<Singleton>>{
    - LoadButton: GeonBit.UI.Button
    - DeleteButton: GeonBit.UI.Button
    - MenuButton:  GeonBit.UI.Button
    - LoadSaveFileList(): void
    - DeleteSaveFile(): void
    - DeleteSaveSlot(): void
    
    + GameLoadPressed(entity: GeonBit.UI.Entity): void
    + GameDeletePressed(entity: GeonBit.UI.Entity): void
    + MenuPressed(entity: GeonBit.UI.Entity): void
}

class NewGameMenu <<Singleton>>{
    - StartGameButton: GeonBit.UI.Button
    - MenuButton: GeonBit.UI.Button
    - DifficultyRadioButtons: GeonBit.UI.RadioButton[]
    - NameInput: GeonBit.UI.TextInput
    - InitalizeNewGame(): void
    
    + StartGamePressed(entity: GeonBit.UI.Entity): void
    + MenuPressed(entity: GeonBit.UI.Entity): void
}

class DefaultAnimalSelectorPopup<<Singleton>> extends PopupMenu{
}

class PauseMenu <<Singleton>> extends PopupMenu {
    - ResumeButton: GeonBit.UI.Button
    - SaveButton: GeonBit.UI.Button
    - SaveAndExitButton: GeonBit.UI.Button
    - MenuButton: GeonBit.UI.Button
    
    + ResumePressed(entity: GeonBit.UI.Entity): void
    + SavePressed(entity: GeonBit.UI.Entity): void
    + SaveAndMenuPressed(entity: GeonBit.UI.Entity): void
    + MenuPressed(entity: GeonBit.UI.Entity): void
    + TogglePauseMenu(): void
    + Update(gameTime: GameTime): void
}

class LoadingScene<<Singleton>>{   
    + LoadNewGame(parkname: string, difficulty: GameDifficulty) : void
    + LoadSave(parkname: string, slotNumber: int) : void
    + Update(gameTime: GameTime): void
}

class DebugConsole <<Singleton>> extends PopupMenu {
    - TextInput: GeonBit.UI.Textinput
    - ConsoleLog: GeonBit.UI.Paragraph
    
    + ToggleDebugConsole(): void
    + Write(text: string): void
    + update(gameTime: GameTime): void
}

class StatusBar<<Singleton>> extends PopupMenu {

}

class CategoryMenu extends PopupMenu {

}

class Shop<<Singleton>>{
    + BuyAnimal(animalSpecies: AnimalSpecies, gender: Gender): void
}

class AlertMenu extends PopupMenu {
    - Header: GeonBit.UI.Header
    - Text: GeonBit.UI.Paragraph
    - Button1: GeonBit.UI.Button
    - Button2: GeonBit.UI.Button?
    - AlertQueue: Queue <<static>>
    
    + AlertMenu(header: string, text: string, btn1: string)
    + AlertMenu(header: string, text: string, btn1: string, btn2: string)
}

abstract class PopupMenu{
    + Show(): void
    + Hide(): void
}

class EntityManager extends PopupMenu {
    - rangers: Ranger[]
    - animals: Animal[]
    + rangerTarget: GeonBit.UI.Dropdown
    
    + UpdateRangers(): void
    + UpdateAnimals(): void
}

class EntityController extends PopupMenu {
    - image: GeonBit.UI.Image
    - info: GeonBit.UI.List
    - removeButton: GeonBit.UI.Button
    
    + EntityController(entity: Entity)
}

class RangerController extends EntityController {
    + targetSelection: GeonBit.UI.Dropdown
}

class AnimalController extends EntityController {

}
@enduml
```