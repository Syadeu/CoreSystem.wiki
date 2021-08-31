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
    </details>
<details>
  <summary>- Classes</summary>

  - [CoreSystem](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem)
  - CoreSystemSettings
  - [PrefabManager](https://github.com/Syadeu/CoreSystem/wiki/PrefabManager)
  - [PrefabList](https://github.com/Syadeu/CoreSystem/wiki/PrefabList)
  - [ManagedRecycleObject](https://github.com/Syadeu/CoreSystem/wiki/ManagedRecycleObject)
  - [RenderManager](https://github.com/Syadeu/CoreSystem/wiki/RenderManager)
  - [RenderController](https://github.com/Syadeu/CoreSystem/wiki/RenderController)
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
  - [SQLiteExcuteException](https://github.com/Syadeu/CoreSystem/wiki/SQLiteExcuteExcpetion)
</details>

***

<details>
  <summary>- Syadeu.Presentation</summary>

  - [PresentationManager](https://github.com/Syadeu/CoreSystem/wiki/PresentationManager)
  - SceneList
  - [EntityDataList](https://github.com/Syadeu/CoreSystem/wiki/EntityDataList)
  - CustomLoadingScene
  - [DefaultPresentationGroup](https://github.com/Syadeu/CoreSystem/wiki/DefaultPresentationGroup)
  - [PresentationGroupEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationGroupEntity)
  - [PresentationSystemEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity)
  - [IPresentationSystemGroup](https://github.com/Syadeu/CoreSystem/wiki/IPresentationSystemGroup)
  - [PresentationSystemGroup\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemGroup)
  - [PresentationSystem\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystem)
  - [IReference](https://github.com/Syadeu/CoreSystem/wiki/IReference)
  - [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference)
  - SubSystemAttribute
  - LoadingSceneSetupEntity
  - SceneReference
  - SceneSystem
  - EntitySystem
  - EntityBoundSystem
  - EntityRaycastSystem
  - EntityExtensionMethods
  - AttributeAcceptOnlyAttribute
  - EntityAcceptOnlyAttribute
  - RaycastInfo
  - IEntityData
  - ObjectBase
  - ProcessorBase
</details>
<details>
  <summary>- Syadeu.Presentation.Proxy</summary>

  - GameObjectProxySystem
  - Cluster
  - ClusterGroup
  - ClusterID
  - ClusterItem
  - IComponentID
  - ComponentID
  - NativeProxyData
  - ITransform
  - IProxyTransform
  - IUnityTransform
  - ProxyTransform
  - UnityTransform
  - RecycleableMonobehaviour
  - ManagedRecycleObject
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
  <summary>- Syadeu.Presentation.Entities</summary>

  - ConvertedEntity
  - ConvertedEntityComponent
  - IEntity
  - Entity
  - EntityBase
  - EntityData
  - EntityDataBase
  - EntityDataProcessor
  - ObjectEntity
  - UIObjectEntity
</details>
<details>
  <summary>- Syadeu.Presentation.Attributes</summary>

  - IAttribute
  - IAttributeOnProxy
  - IAttributeOnProxyCreated
  - IAttributeOnProxyRemoved
  - AttributeBase
  - AttributeProcessor
  - CreateEntityAttribute
  - TriggerBoundAttribute
  - NavAgentAttribute
  - NavObstacleAttribute
  - AnimatorAttribute
  - AnimatorComponent
</details>
<details>
  <summary>- Syadeu.Presentation.Actions</summary>

  - ActionBase
  - InstanceActionBase
  - InstanceAction
  - ParamActionBase
  - ParamAction
  - StatefulActionBase
  - StateBase
  - TriggerActionBase
  - TriggerAction
</details>
<details>
  <summary>- Syadeu.Presentation.Render</summary>

  - CameraData
  - CameraFrustum
  - IntersectionType
  - RenderSystem
  - WorldCanvasSystem
</details>
<details>
  <summary>- Syadeu.Presentation.Data</summary>

  - DataContainerSystem
  - DataObjectBase
  - EntityAnimationClipEventData
</details>
<details>
  <summary>- Syadeu.Presentation.Events</summary>

  - EventSystem
  - SynchronizedEventBase
  - SynchronizedEvent
  - EntityTriggerBoundEvent
  - OnEntityInvisibleEvent
  - OnEntityVisibleEvent
  - OnMoveStateChangedEvent
  - OnTransformChangedEvent
</details>

