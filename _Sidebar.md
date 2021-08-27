<details>
  <summary>- Interfaces</summary>

  - [IStaticManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticManager)  
  - [IStaticMonoManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticMonoManager)  
  - [IStaticDataManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticDataManager)  
  - [IJob](https://github.com/Syadeu/CoreSystem/wiki/IJob)  
  - [ISQLiteReadOnlyTable](https://github.com/Syadeu/CoreSystem/wiki/ISQLiteReadOnlyTable)  
  - [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation)  
  - [IRecycleable](https://github.com/Syadeu/CoreSystem/wiki/IRecycleable)  
  - [ITag](https://github.com/Syadeu/CoreSystem/wiki/ITag)  
  - [ITerminate](https://github.com/Syadeu/CoreSystem/wiki/ITerminate)  
</details>
<details>
  <summary>- Enums</summary>

  - [Direction](https://github.com/Syadeu/CoreSystem/wiki/Direction)
  - [SystemFlag](https://github.com/Syadeu/CoreSystem/wiki/SystemFlag)
  - [CoreSystemExceptionFlag](https://github.com/Syadeu/CoreSystem/wiki/CoreSystemExceptionFlag)
  - UserTagFlag
  - CustomTagFlag
  - ObValueDetection
  - ConsoleFlag
  - CommandSetting
</details>
<details>
  <summary>- Attributes</summary>

  - [CustomStaticSettingAttribute](https://github.com/Syadeu/CoreSystem/wiki/CustomStaticSettingAttribute)
  - [StaticManagerIntializeOnLoadAttribute](https://github.com/Syadeu/CoreSystem/wiki/StaticManagerIntializeOnLoadAttribute)
  - [CreatureDataAttribute](https://github.com/Syadeu/CoreSystem/wiki/CreatureDataAttribute)
  - [SQLiteTableAttribute](https://github.com/Syadeu/CoreSystem/wiki/SQLiteTableAttribute)
  - [SQLiteDatabaseAttribute](https://github.com/Syadeu/CoreSystem/wiki/SQLiteDatabaseAttribute)
</details>
<details>
  <summary>- Abstract Classes</summary>

  - [StaticManager](https://github.com/Syadeu/CoreSystem/wiki/StaticManager)
  - [StaticDataManager](https://github.com/Syadeu/CoreSystem/wiki/StaticDataManager)
  - [MonoManager](https://github.com/Syadeu/CoreSystem/wiki/MonoManager)
  - [StaticManagerEntity](https://github.com/Syadeu/CoreSystem/wiki/StaticManagerEntity)
  - [StaticSettingEntity](https://github.com/Syadeu/CoreSystem/wiki/StaticSettingEntity)
  - [ManagerEntity](https://github.com/Syadeu/CoreSystem/wiki/ManagerEntity)
  - [SettingEntity](https://github.com/Syadeu/CoreSystem/wiki/SettingEntity)
  - [RecycleableMonoBehaviour](https://github.com/Syadeu/CoreSystem/wiki/RecycleableMonoBehaviour)
  - [RecycleableDatabase](https://github.com/Syadeu/CoreSystem/wiki/RecycleableDatabase)
  - ObservableBag
  - DataBehaviour
  - DataComponent
</details>
<details>
  <summary>- Classes</summary>

  - [CoreSystem](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem)
  - SyadeuSettings
  - [GridManager](https://github.com/Syadeu/CoreSystem/wiki/GridManager)
    - [BinaryWrapper](https://github.com/Syadeu/CoreSystem/wiki/GridManager-BinaryWrapper)
    - BinaryGrid
    - BinaryGridCell
    - [Grid](https://github.com/Syadeu/CoreSystem/wiki/GridManager-Grid)
    - [GridCell](https://github.com/Syadeu/CoreSystem/wiki/GridManager-GridCell)
    - [GridRange](https://github.com/Syadeu/CoreSystem/wiki/GridManager-GridRange)
  - [PrefabManager](https://github.com/Syadeu/CoreSystem/wiki/PrefabManager)
  - [PrefabList](https://github.com/Syadeu/CoreSystem/wiki/PrefabList)
  - [ManagedRecycleObject](https://github.com/Syadeu/CoreSystem/wiki/ManagedRecycleObject)
  - [RenderManager](https://github.com/Syadeu/CoreSystem/wiki/RenderManager)
  - [RenderController](https://github.com/Syadeu/CoreSystem/wiki/RenderController)
  - [CreatureManager](https://github.com/Syadeu/CoreSystem/wiki/CreatureManager)
  - [ConsoleWindow](https://github.com/Syadeu/CoreSystem/wiki/ConsoleWindow)
    - CommandDefinition
    - CommandField
    - CommandRequires
  - [FMODSystem](https://github.com/Syadeu/CoreSystem/wiki/FMODSystem)
    * [FMODSettings](https://github.com/Syadeu/CoreSystem/wiki/FMODSettings)
    * [FMODListener](https://github.com/Syadeu/CoreSystem/wiki/FMODListener)
    * [FMODSound](https://github.com/Syadeu/CoreSystem/wiki/FMODSound)
    * [SoundList](https://github.com/Syadeu/CoreSystem/wiki/SoundList)
    * [SoundListGUID](https://github.com/Syadeu/CoreSystem/wiki/SoundListGUID)
    * [SoundGUID](https://github.com/Syadeu/CoreSystem/wiki/SoundGUID)
    * SoundRoom
    * [SoundDriver](https://github.com/Syadeu/CoreSystem/wiki/SoundDriver)
  - UserTagNameModule
  - CustomTagNameModule
  - Timer
  - [BackgroundJob](https://github.com/Syadeu/CoreSystem/wiki/BackgroundJob)
  - [ForegroundJob](https://github.com/Syadeu/CoreSystem/wiki/ForegroundJob)
  - WaitForBackgroundJob
  - WaitForBackgroundJobWorker
  - WaitForForegroundJob
  - WaitForTimer
  - [BackgroundJobWorker](https://github.com/Syadeu/CoreSystem/wiki/BackgroundJobWorker)
  - ObArray
  - ObClass
  - ObDictionary
  - ObList
  - ObQueue
  - ObValue
  - ExtensionMethods
  - ThreadSafe
</details>
<details>
  <summary>- Structs</summary>

  - [CoreRoutine](https://github.com/Syadeu/CoreSystem/wiki/CoreRoutine)
  - [GridManager.BinaryWrapper](https://github.com/Syadeu/CoreSystem/wiki/GridManager-BinaryWrapper)
  - [GridManager.BinaryGrid](https://github.com/Syadeu/CoreSystem/wiki/GridManager-BinaryGrid)
  - [GridManager.BinaryGridCell](https://github.com/Syadeu/CoreSystem/wiki/GridManager-BinaryGridCell)
  - [GridManager.Grid](https://github.com/Syadeu/CoreSystem/wiki/GridManager-Grid)
  - [GridManager.GridCell](https://github.com/Syadeu/CoreSystem/wiki/GridManager-GridCell)
  - [GridManager.GridRange](https://github.com/Syadeu/CoreSystem/wiki/GridManager-GridRange)
  - [SQLiteDatabase](https://github.com/Syadeu/CoreSystem/wiki/SQLiteDatabase)
  - [SQLiteTable](https://github.com/Syadeu/CoreSystem/wiki/SQLiteTable)
  - [SQLiteColumn](https://github.com/Syadeu/CoreSystem/wiki/SQLiteColumn)
  - [SQLiteVersionInfoTableData](https://github.com/Syadeu/CoreSystem/wiki/SQLiteVersionInfoTableData)
  - Bound
  - Pole
  - Vector2
  - Vector3
</details>
<details>
  <summary>- Exceptions</summary>

  - [CoreSystemException](https://github.com/Syadeu/CoreSystem/wiki/CoreSystemException)
  - [SQLiteAssertException](https://github.com/Syadeu/CoreSystem/wiki/SQLiteAssertException)
  - [SQLiteUnreadableException](https://github.com/Syadeu/CoreSystem/wiki/SQLiteUnreadableException)
  - [SQLiteExcuteExcpetion](https://github.com/Syadeu/CoreSystem/wiki/SQLiteExcuteExcpetion)
</details>

***

<details>
  <summary>- Syadeu.Presentation</summary>

  - PresentationManager
  - SceneList
  - [EntityDataList](https://github.com/Syadeu/CoreSystem/wiki/EntityDataList)
  - CustomLoadingScene
  - DefaultPresentationGroup
  - DataContainerSystem
  - PresentationGroupEntity
  - PresentationSystemEntity
  - IPresentationSystemGroup
  - [IReference](https://github.com/Syadeu/CoreSystem/wiki/IReference)
  - SubSystemAttribute
  - LoadingSceneSetupEntity
  - SceneReference
  - SceneSystem
</details>
<details>
  <summary>- Syadeu.Presentation.Internal</summary>

  - IAfterPresentation
  - IAttributeProcessor
  - IBeforePresentation
  - IEntityDataProcessor
  - IInitPresentation
  - IOnPresentation
  - IPresentationRegister
  - IProcessor
  - PresentationSystemEntity
</details>
<details>
  <summary>- Syadeu.Presentation.Render</summary>

  - CameraData
  - CameraFrustum
  - IntersectionType
  - RenderSystem
  - WorldCanvasSystem
</details>

