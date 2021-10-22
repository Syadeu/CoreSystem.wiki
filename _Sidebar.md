<details>
  <summary>- Interfaces</summary>

  - [IStaticManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticManager)  
  - [IStaticMonoManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticMonoManager)  
  - [IStaticDataManager](https://github.com/Syadeu/CoreSystem/wiki/IStaticDataManager)  
  - [IJob](https://github.com/Syadeu/CoreSystem/wiki/IJob)  
  - [ISQLiteReadOnlyTable](https://github.com/Syadeu/CoreSystem/wiki/ISQLiteReadOnlyTable)  
  - [IRecycleable](https://github.com/Syadeu/CoreSystem/wiki/IRecycleable)  
  - [ITag](https://github.com/Syadeu/CoreSystem/wiki/ITag)  
  - [ITerminate](https://github.com/Syadeu/CoreSystem/wiki/ITerminate)  
</details>
<details>
  <summary>- Enums</summary>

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
  - [RecycleableDatabase](https://github.com/Syadeu/CoreSystem/wiki/RecycleableDatabase)
  - ObservableBag
    </details>
<details>
  <summary>- Classes</summary>

  - [CoreSystem](https://github.com/Syadeu/CoreSystem/wiki/CoreSystem)
  - CoreSystemSettings
  - [PrefabManager](https://github.com/Syadeu/CoreSystem/wiki/PrefabManager)
  - [PrefabList](https://github.com/Syadeu/CoreSystem/wiki/PrefabList)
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
  - [SceneList](https://github.com/Syadeu/CoreSystem/wiki/SceneList)
  - [EntityDataList](https://github.com/Syadeu/CoreSystem/wiki/EntityDataList)
  - CustomLoadingScene
  - [DefaultPresentationGroup](https://github.com/Syadeu/CoreSystem/wiki/DefaultPresentationGroup)
  - [PresentationGroupEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationGroupEntity)
  - [IPresentationSystemGroup](https://github.com/Syadeu/CoreSystem/wiki/IPresentationSystemGroup)
  - [PresentationSystemGroup\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemGroup)
  - [PresentationSystem\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystem)
  - PresentationSystem\<TGroup, TSystem>
  - [PresentationSystemEntity\<T>](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity%60T)
  - PresentationSystemModule\<TSystem>
  - PresentationSystemID
  - INotifySystemModule\<TModule>
  - IExecutable\<T>
  - PresentationLoop
  - PresentationResult
  - [IReference](https://github.com/Syadeu/CoreSystem/wiki/IReference)
  - [Reference](https://github.com/Syadeu/CoreSystem/wiki/Reference)
  - [SubSystemAttribute](https://github.com/Syadeu/CoreSystem/wiki/SubSystemAttribute)
  - LoadingSceneSetupEntity
  - SceneReference
  - SceneSystem
  - [EntitySystem](https://github.com/Syadeu/CoreSystem/wiki/EntitySystem)
  - [EntityBoundSystem](https://github.com/Syadeu/CoreSystem/wiki/EntityBoundSystem)
  - [EntityRaycastSystem](https://github.com/Syadeu/CoreSystem/wiki/EntityRaycastSystem)
  - [EntityExtensionMethods](https://github.com/Syadeu/CoreSystem/wiki/EntityExtensionMethods)
  - [AttributeAcceptOnlyAttribute](https://github.com/Syadeu/CoreSystem/wiki/AttributeAcceptOnlyAttribute)
  - [EntityAcceptOnlyAttribute](https://github.com/Syadeu/CoreSystem/wiki/EntityAcceptOnlyAttribute)
  - CoroutineSystem
  - CoroutineJob
  - ICoroutineJob
  - UpdateLoop
  - [RaycastInfo](https://github.com/Syadeu/CoreSystem/wiki/RaycastInfo)
  - [ObjectBase](https://github.com/Syadeu/CoreSystem/wiki/ObjectBase)
  - [ProcessorBase](https://github.com/Syadeu/CoreSystem/wiki/ProcessorBase)
  - WaitForPresentationSystem\<T>
  - WaitForProxy\<T>
</details>
<details>
  <summary>- Syadeu.Collections</summary>

  - [AABB](https://github.com/Syadeu/CoreSystem/wiki/AABB)
  - [Plane](https://github.com/Syadeu/CoreSystem/wiki/Plane)
  - [PropertyBlockBase](https://github.com/Syadeu/CoreSystem/wiki/PropertyBlockBase)
  - [PropertyBlock\<T>](https://github.com/Syadeu/CoreSystem/wiki/PropertyBlock%60T)
  - [ActionWrapper](https://github.com/Syadeu/CoreSystem/wiki/ActionWrapper)
  - BinaryGrid
  - [CLRContainer](https://github.com/Syadeu/CoreSystem/wiki/CLRContainer)
  - [CLRSingleTone](https://github.com/Syadeu/CoreSystem/wiki/CLRSingleTone)
  - [CLSTypedDictionary\<TValue>](https://github.com/Syadeu/CoreSystem/wiki/CLSTypedDictionary%60TValue)
  - [CLSTypedDictionary\<TKey, TValue>](https://github.com/Syadeu/CoreSystem/wiki/CLSTypedDictionary%60TKey%60TValue)
  - [Direction](https://github.com/Syadeu/CoreSystem/wiki/Direction)
  - [EntityID](https://github.com/Syadeu/CoreSystem/wiki/EntityID)
  - [EntityShortID](https://github.com/Syadeu/CoreSystem/wiki/EntityShortID)
  - [IEntityDataID](https://github.com/Syadeu/CoreSystem/wiki/IEntityDataID)
  - [IInstance](https://github.com/Syadeu/CoreSystem/wiki/IInstance)
  - [IInstance\<T>](https://github.com/Syadeu/CoreSystem/wiki/IInstance%60T)
  - [Instance](https://github.com/Syadeu/CoreSystem/wiki/Instance)
  - [Instance\<T>](https://github.com/Syadeu/CoreSystem/wiki/Instance%60T)
  - [InstanceID](https://github.com/Syadeu/CoreSystem/wiki/InstanceID)
  - [FixedInstanceList16\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedInstanceList16%60T)
  - [FixedInstanceList64\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedInstanceList64%60T)
  - [IFixedReference](https://github.com/Syadeu/CoreSystem/wiki/IFixedReference)
  - [IFixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/IFixedReference%60T)
  - [FixedReference](https://github.com/Syadeu/CoreSystem/wiki/FixedReference)
  - [FixedReference\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedReference%60T)
  - [FixedReferenceList16\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedReferenceList16%60T)
  - [FixedReferenceList64\<T>](https://github.com/Syadeu/CoreSystem/wiki/FixedReferenceList64%60T)
  - [IFixedReferenceList\<T>](https://github.com/Syadeu/CoreSystem/wiki/IFixedReferenceList%60T)
  - [FixedListExtensionMethods](https://github.com/Syadeu/CoreSystem/wiki/FixedListExtensionMethods)
  - [IEntity](https://github.com/Syadeu/CoreSystem/wiki/IEntity)
  - [IEntityData](https://github.com/Syadeu/CoreSystem/wiki/IEntityData)
  - [IAttribute](https://github.com/Syadeu/CoreSystem/wiki/IAttribute)
  - [IObject](https://github.com/Syadeu/CoreSystem/wiki/IObject)
  - [IEntityComponent](https://github.com/Syadeu/CoreSystem/wiki/IEntityComponent)
  - [IPrefabReference](https://github.com/Syadeu/CoreSystem/wiki/IPrefabReference)
  - [IPrefabResource](https://github.com/Syadeu/CoreSystem/wiki/IPrefabResource)
  - [IEmpty](https://github.com/Syadeu/CoreSystem/wiki/IEmpty)
  - [IValidation](https://github.com/Syadeu/CoreSystem/wiki/IValidation)
  - [FNV1a32](https://github.com/Syadeu/CoreSystem/wiki/FNV1a32)
  - [FNV1a64](https://github.com/Syadeu/CoreSystem/wiki/FNV1a64)
  - [Hash](https://github.com/Syadeu/CoreSystem/wiki/Hash)
</details>
<details>
  <summary>- Syadeu.Collections.Converters</summary>

  - [AABBJsonConverter](https://github.com/Syadeu/CoreSystem/wiki/AABBJsonConverter)
  - [HashJsonConverter](https://github.com/Syadeu/CoreSystem/wiki/HashJsonConverter)
  - [PrefabReferenceJsonConverter](https://github.com/Syadeu/CoreSystem/wiki/PrefabReferenceJsonConverter)
</details>
<details>
  <summary>- Syadeu.Collections.Proxy</summary>

  - [IProxyMonobehaviour](https://github.com/Syadeu/CoreSystem/wiki/IProxyMonobehaviour)
  - [IProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/IProxyTransform)
  - [ITransform](https://github.com/Syadeu/CoreSystem/wiki/ITransform)
</details>
<details>
  <summary>- Syadeu.Presentation.Proxy</summary>

  - [GameObjectProxySystem](https://github.com/Syadeu/CoreSystem/wiki/GameObjectProxySystem)
  - [Cluster\<T>](https://github.com/Syadeu/CoreSystem/wiki/Cluster)
  - [ClusterGroup\<T>](https://github.com/Syadeu/CoreSystem/wiki/ClusterGroup)
  - [ClusterID](https://github.com/Syadeu/CoreSystem/wiki/ClusterID)
  - [ClusterItem\<T>](https://github.com/Syadeu/CoreSystem/wiki/ClusterItem)
  - [IComponentID](https://github.com/Syadeu/CoreSystem/wiki/IComponentID)
  - [ComponentID](https://github.com/Syadeu/CoreSystem/wiki/ComponentID)
  - [NativeProxyData](https://github.com/Syadeu/CoreSystem/wiki/NativeProxyData)
  - [ProxyTransformData](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransformData)
  - [IUnityTransform](https://github.com/Syadeu/CoreSystem/wiki/IUnityTransform)
  - [ProxyTransform](https://github.com/Syadeu/CoreSystem/wiki/ProxyTransform)
  - [UnityTransform](https://github.com/Syadeu/CoreSystem/wiki/UnityTransform)
  - [RecycleableMonoBehaviour](https://github.com/Syadeu/CoreSystem/wiki/RecycleableMonoBehaviour)
  - [ManagedRecycleObject](https://github.com/Syadeu/CoreSystem/wiki/ManagedRecycleObject)
</details>
<details>
  <summary>- Syadeu.Presentation.Internal</summary>

  - [IAfterPresentation](https://github.com/Syadeu/CoreSystem/wiki/IAfterPresentation)
  - [IAttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/IAttributeProcessor)
  - [IBeforePresentation](https://github.com/Syadeu/CoreSystem/wiki/IBeforePresentation)
  - [IEntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/IEntityDataProcessor)
  - [IInitPresentation](https://github.com/Syadeu/CoreSystem/wiki/IInitPresentation)
  - [IOnPresentation](https://github.com/Syadeu/CoreSystem/wiki/IOnPresentation)
  - [IPresentationRegister](https://github.com/Syadeu/CoreSystem/wiki/IPresentationRegister)
  - [IProcessor](https://github.com/Syadeu/CoreSystem/wiki/IProcessor)
  - [PresentationSystemEntity](https://github.com/Syadeu/CoreSystem/wiki/PresentationSystemEntity)
</details>
<details>
  <summary>- Syadeu.Presentation.Entities</summary>

  - [ConvertedEntity](https://github.com/Syadeu/CoreSystem/wiki/ConvertedEntity)
  - [ConvertedEntityComponent](https://github.com/Syadeu/CoreSystem/wiki/ConvertedEntityComponent)
  - [Entity\<T>](https://github.com/Syadeu/CoreSystem/wiki/Entity)
  - [EntityBase](https://github.com/Syadeu/CoreSystem/wiki/EntityBase)
  - [EntityData\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityData)
  - [EntityDataBase](https://github.com/Syadeu/CoreSystem/wiki/EntityDataBase)
  - [EntityDataProcessor](https://github.com/Syadeu/CoreSystem/wiki/EntityDataProcessor)
  - [EntityDataProcessor\<T>](https://github.com/Syadeu/CoreSystem/wiki/EntityDataProcessor%60T)
  - [ObjectEntity](https://github.com/Syadeu/CoreSystem/wiki/ObjectEntity)
  - [UIObjectEntity](https://github.com/Syadeu/CoreSystem/wiki/UIObjectEntity)
</details>
<details>
  <summary>- Syadeu.Presentation.Attributes</summary>

  - [IAttributeOnProxy](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxy)
  - [IAttributeOnProxyCreated](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxyCreated)
  - [IAttributeOnProxyRemoved](https://github.com/Syadeu/CoreSystem/wiki/IAttributeOnProxyRemoved)
  - [AttributeBase](https://github.com/Syadeu/CoreSystem/wiki/AttributeBase)
  - [AttributeProcessor](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor)
  - [AttributeProcessor\<T>](https://github.com/Syadeu/CoreSystem/wiki/AttributeProcessor%60T)
  - [CreateEntityAttribute](https://github.com/Syadeu/CoreSystem/wiki/CreateEntityAttribute)
  - [TriggerBoundAttribute](https://github.com/Syadeu/CoreSystem/wiki/TriggerBoundAttribute)
  - [NavAgentAttribute](https://github.com/Syadeu/CoreSystem/wiki/NavAgentAttribute)
  - [NavObstacleAttribute](https://github.com/Syadeu/CoreSystem/wiki/NavObstacleAttribute)
  - AnimatorAttribute
  - AnimatorComponent
</details>
<details>
  <summary>- Syadeu.Presentation.Components</summary>

  - [EntityComponentSystem](https://github.com/Syadeu/CoreSystem/wiki/EntityComponentSystem)
  - [EntityNotifiedComponentModule](https://github.com/Syadeu/CoreSystem/wiki/EntityNotifiedComponentModule)
  - [EntityComponentConstrains](https://github.com/Syadeu/CoreSystem/wiki/EntityComponentConstrains)
  - [INotifyComponent\<TComponent>](https://github.com/Syadeu/CoreSystem/wiki/INotifyComponent)
</details>
<details>
  <summary>- Syadeu.Presentation.Actions</summary>

  - [ActionSystem](https://github.com/Syadeu/CoreSystem/wiki/ActionSystem)
  - [ActionBase](https://github.com/Syadeu/CoreSystem/wiki/ActionBase)
  - [InstanceAction](https://github.com/Syadeu/CoreSystem/wiki/InstanceAction)
  - [TriggerAction](https://github.com/Syadeu/CoreSystem/wiki/TriggerAction)
  - [TriggerPredicateAction](https://github.com/Syadeu/CoreSystem/wiki/TriggerPredicateAction)
  - [ActionExtensionMethods](https://github.com/Syadeu/CoreSystem/wiki/ActionExtensionMethods)
  - [FixedLogicTriggerAction](https://github.com/Syadeu/CoreSystem/wiki/FixedLogicTriggerAction)
  - [FixedLogicTriggerAction8](https://github.com/Syadeu/CoreSystem/wiki/FixedLogicTriggerAction8)
  - [LogicTriggerAction](https://github.com/Syadeu/CoreSystem/wiki/LogicTriggerAction)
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

  - [EventSystem](https://github.com/Syadeu/CoreSystem/wiki/EventSystem)
  - [SynchronizedEventBase](https://github.com/Syadeu/CoreSystem/wiki/SynchronizedEventBase)
  - [SynchronizedEvent\<TEvent>](https://github.com/Syadeu/CoreSystem/wiki/SynchronizedEvent%60TEvent)
  - [EntityTriggerBoundEvent](https://github.com/Syadeu/CoreSystem/wiki/EntityTriggerBoundEvent)
  - [OnEntityInvisibleEvent](https://github.com/Syadeu/CoreSystem/wiki/OnEntityInvisibleEvent)
  - [OnEntityVisibleEvent](https://github.com/Syadeu/CoreSystem/wiki/OnEntityVisibleEvent)
  - [OnMoveStateChangedEvent](https://github.com/Syadeu/CoreSystem/wiki/OnMoveStateChangedEvent)
  - [OnTransformChangedEvent](https://github.com/Syadeu/CoreSystem/wiki/OnTransformChangedEvent)
</details>

