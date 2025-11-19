# Aggregates for Future 2.0

## CustomerOnboardingContext

| Aggregate              | Description                                                                 | Invariants                                                                                      | Key events                                                |
|------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| OnboardingApplication  | Заявка клиента на подключение к платформе и продуктам                      | Одна активная заявка на клиента, переход статусов Draft Submitted Approved Rejected упорядочен | ApplicationSubmitted ApplicationApproved ApplicationRejected |
| KycCheck               | Проверка личности и скоринга риска                                         | Для одной заявки одна завершенная проверка, результат не меняется без новой проверки           | KycCheckStarted KycCheckCompleted                         |

## CustomerProfileContext

| Aggregate       | Description                                              | Invariants                                                                 | Key events                                           |
|-----------------|----------------------------------------------------------|----------------------------------------------------------------------------|------------------------------------------------------|
| Customer        | Профиль клиента Будущее 2.0                              | Идентификатор клиента уникален, обязательные поля заполнены               | CustomerRegistered CustomerVerified CustomerUpdated  |
| Consent         | Согласия клиента на обработку данных и коммуникации     | Каждое согласие привязано к клиенту и типу операции, история версионируется | ConsentGiven ConsentWithdrawn                        |

## ProductCatalogContext

| Aggregate   | Description                                   | Invariants                                                                 | Key events                                    |
|-------------|-----------------------------------------------|----------------------------------------------------------------------------|-----------------------------------------------|
| Product     | Продукт или тариф платформы или партнера      | Продукт активен только при статусе Active, цены не пустые                 | ProductCreated ProductUpdated ProductDisabled |
| Offering    | Пакет из нескольких продуктов под одной офертой | В оферте только продукты из доступного каталога                           | OfferingCreated OfferingUpdated OfferingDisabled |

## ContractManagementContext

| Aggregate   | Description                                                | Invariants                                                                                     | Key events                                                       |
|-------------|------------------------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| Contract    | Договор или подписка клиента на продукт или оферту        | Договор привязан к одному клиенту и одному продукту или оферте, статус проходит жизненный цикл | ContractCreated ContractActivated ContractSuspended ContractTerminated |
| ServiceCase | Сервисный кейс по договору                                | Кейс относится к одному договору, закрытый кейс не редактируется                              | ServiceCaseOpened ServiceCaseUpdated ServiceCaseClosed           |

## BillingAndPaymentsContext

| Aggregate   | Description                                | Invariants                                                                 | Key events                                              |
|-------------|--------------------------------------------|----------------------------------------------------------------------------|---------------------------------------------------------|
| Invoice     | Счет на оплату по договору                 | Счет всегда привязан к одному договору, сумма неотрицательна             | InvoiceIssued InvoiceCancelled                          |
| Payment     | Платеж по счету                            | Платеж относится к одному счету, статус проходит Pending Succeeded Failed | PaymentReceived PaymentFailed PaymentRefunded           |

## AnalyticsAndDwhContext

| Aggregate       | Description                                      | Invariants                                                                 | Key events                                        |
|-----------------|--------------------------------------------------|----------------------------------------------------------------------------|---------------------------------------------------|
| CustomerSegment | Сегмент клиентов для маркетинга и аналитики     | Критерии сегмента неизменяемы после публикации версии                     | SegmentBuilt SegmentRefreshed                     |
| RiskModel       | Модель скоринга и ее версия                      | У активной модели фиксирован набор входных полей                          | RiskScoreCalculated RiskModelDeployed             |

## LegacyIntegrationContext

| Aggregate           | Description                                                    | Invariants                                                                 | Key events                                      |
|---------------------|----------------------------------------------------------------|----------------------------------------------------------------------------|-------------------------------------------------|
| LegacySyncChannel   | Канал синхронизации с конкретной легаси системой              | Для канала описана схема маппинга полей и политика повтора                 | LegacyEventIngested LegacySyncFailed            |
| ExternalPartnerLink | Интеграция с внешним партнером по API или файловому обмену    | Один активный контракт на партнера, спецификация формата версионируется    | PartnerEventReceived PartnerContractUpdated     |
