# Uzum API Documentation

Вариация спеки YD

## Загальна інформація

- **Формат специфікації:** Swagger 2.0
- **Версія API:** 1.0.0
- **Host:** `localhost`
- **Base path:** `/`
- **Схеми:** `http`
- **Consumes:** `application/json`
- **Produces:** `application/json`

## Загальні параметри

Нижче наведені спільні параметри, які повторно використовуються в ендпоїнтах.

| Ключ у spec | HTTP назва | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `customerPublicID` | `X-Vendor-ID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `acceptLanguage` | `Accept-Language` | `header` | `string` | так | Предпочитаемый язык ответа |  |
| `claimID` | `claim_id` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `limit` | `limit` | `query` | `integer` | ні | Максимальное количество возвращаемых записей | minimum: `1`; maximum: `1000` |
| `changeRequestID` | `request_id` | `query` | `string` | так | Уникальный идентификатор запроса на редактирование (токен идемпотентности) | minLength: `1`; maxLength: `63` |
| `requestID` | `request_id` | `query` | `string` | так | Токен идемпотентности. Допускаются буквы, цифры, другие символы. Чтобы гарантировать уникальность значений, рекомендуем использовать формат uuid и его производные. | minLength: `1`; maxLength: `128` |
| `claimVersion` | `version` | `query` | `integer` | так | Версия, с которой идет изменение (int64) |  |

## Зміст

### Ендпоїнти
- [`POST /v2/claims/callback`](#endpoint-post-v2-claims-callback) — Тестовая ручка для коллбэков
- [`POST /v2/claims/accept`](#endpoint-post-v2-claims-accept) — Подтверждение заявки
- [`POST /v2/claims/cancel`](#endpoint-post-v2-claims-cancel) — Отмена заявки
- [`POST /v2/claims/cancel-info`](#endpoint-post-v2-claims-cancel-info) — Условия отмены
- [`POST /v2/claims/create`](#endpoint-post-v2-claims-create) — Создание заявки
- [`POST /v2/claims/edit`](#endpoint-post-v2-claims-edit) — Редактирование заявки до подтверждения
- [`POST /v2/claims/info`](#endpoint-post-v2-claims-info) — Получение информации по заявке
- [`GET /v2/claims/performer-position`](#endpoint-get-v2-claims-performer-position) — Местоположение курьера
- [`POST /v2/driver-voiceforwarding`](#endpoint-post-v2-driver-voiceforwarding) — Телефон курьера

### Моделі
- [AddressFullname](#model-addressfullname)
- [CallbackProperties](#model-callbackproperties)
- [CancelInfoCancelState](#model-cancelinfocancelstate)
- [CancelState](#model-cancelstate)
- [CargoItemSizes](#model-cargoitemsizes)
- [CargoOptions](#model-cargooptions)
- [CargoPointAddress](#model-cargopointaddress)
- [CargoPointSkipConfirmation](#model-cargopointskipconfirmation)
- [CargoType](#model-cargotype)
- [ClaimId](#model-claimid)
- [ClaimPointId](#model-claimpointid)
- [ClaimPricing](#model-claimpricing)
- [ClaimStatus](#model-claimstatus)
- [ClaimWarning](#model-claimwarning)
- [ClaimWarningCodeApi](#model-claimwarningcodeapi)
- [ClaimWarningSourceApi](#model-claimwarningsourceapi)
- [ClaimsAcceptRequest](#model-claimsacceptrequest)
- [ClaimsAcceptResponse200](#model-claimsacceptresponse200)
- [ClaimsAcceptResponse404](#model-claimsacceptresponse404)
- [ClaimsAcceptResponse409](#model-claimsacceptresponse409)
- [CA409Code](#model-ca409code)
- [ClaimsAcceptResponse429](#model-claimsacceptresponse429)
- [ClaimsCancelInfoResponse200](#model-claimscancelinforesponse200)
- [ClaimsCancelInfoResponse400](#model-claimscancelinforesponse400)
- [ClaimsCancelInfoResponse404](#model-claimscancelinforesponse404)
- [ClaimsCancelRequest](#model-claimscancelrequest)
- [ClaimsCancelResponse200](#model-claimscancelresponse200)
- [ClaimsCancelResponse400](#model-claimscancelresponse400)
- [ClaimsCancelResponse404](#model-claimscancelresponse404)
- [ClaimsCancelResponse409](#model-claimscancelresponse409)
- [CC409Code](#model-cc409code)
- [ClaimsCreateRequest](#model-claimscreaterequest)
- [ClaimsCreateResponse200](#model-claimscreateresponse200)
- [ClaimsCreateResponse400](#model-claimscreateresponse400)
- [CC400Code](#model-cc400code)
- [ClaimsCreateResponse403](#model-claimscreateresponse403)
- [ClaimsCreateResponse429](#model-claimscreateresponse429)
- [ClaimsEditRequest](#model-claimseditrequest)
- [ClaimsEditResponse200](#model-claimseditresponse200)
- [ClaimsEditResponse400](#model-claimseditresponse400)
- [ClaimsEditResponse403](#model-claimseditresponse403)
- [ClaimsEditResponse404](#model-claimseditresponse404)
- [ClaimsEditResponse409](#model-claimseditresponse409)
- [CE409Code](#model-ce409code)
- [ClaimsEditResponse429](#model-claimseditresponse429)
- [ClaimsInfoResponse200](#model-claimsinforesponse200)
- [ClaimsInfoResponse400](#model-claimsinforesponse400)
- [ClaimsInfoResponse404](#model-claimsinforesponse404)
- [ClaimsInfoResponse429](#model-claimsinforesponse429)
- [PerformerPosition](#model-performerposition)
- [ClaimsPerformerPositionResponse200](#model-claimsperformerpositionresponse200)
- [ClaimsPerformerPositionResponse404](#model-claimsperformerpositionresponse404)
- [ClaimsPerformerPositionResponse409](#model-claimsperformerpositionresponse409)
- [CPP409Code](#model-cpp409code)
- [ClaimsPerformerPositionResponse429](#model-claimsperformerpositionresponse429)
- [ClientOrderId](#model-clientorderid)
- [ClientRequirements](#model-clientrequirements)
- [ContactOnPoint](#model-contactonpoint)
- [ContactWithPhone](#model-contactwithphone)
- [CorpClientId](#model-corpclientid)
- [CreateRequestPaymentOnDelivery](#model-createrequestpaymentondelivery)
- [Currency](#model-currency)
- [CurrencyRules](#model-currencyrules)
- [CustomerFiscalization](#model-customerfiscalization)
- [DriverVoiceForwardingRequest](#model-drivervoiceforwardingrequest)
- [DriverVoiceForwardingResponse200](#model-drivervoiceforwardingresponse200)
- [DriverVoiceForwardingResponse400](#model-drivervoiceforwardingresponse400)
- [DriverVoiceForwardingResponse404](#model-drivervoiceforwardingresponse404)
- [DriverVoiceForwardingResponse409](#model-drivervoiceforwardingresponse409)
- [DVF409Code](#model-dvf409code)
- [Due](#model-due)
- [Eta](#model-eta)
- [ExpectedVisitInterval](#model-expectedvisitinterval)
- [ExternalOrderCost](#model-externalordercost)
- [HumanErrorMessage](#model-humanerrormessage)
- [Inn](#model-inn)
- [InvoiceLink](#model-invoicelink)
- [ItemArticle](#model-itemarticle)
- [ItemFiscalization](#model-itemfiscalization)
- [ItemMark](#model-itemmark)
- [ItemType](#model-itemtype)
- [MatchedCar](#model-matchedcar)
- [Money](#model-money)
- [OptionalReturn](#model-optionalreturn)
- [PaymentComplete](#model-paymentcomplete)
- [PaymentId](#model-paymentid)
- [PaymentMethod](#model-paymentmethod)
- [PerformerInfo](#model-performerinfo)
- [PickupCode](#model-pickupcode)
- [PointType](#model-pointtype)
- [PointVisitStatus](#model-pointvisitstatus)
- [PointVisitTime](#model-pointvisittime)
- [PointWithSharingLink](#model-pointwithsharinglink)
- [RequestBuyout](#model-requestbuyout)
- [RequestCargoRoutePoints](#model-requestcargoroutepoints)
- [RequestCustomerFiscalization](#model-requestcustomerfiscalization)
- [RequestPoint](#model-requestpoint)
- [ResponsePaymentOnDelivery](#model-responsepaymentondelivery)
- [SameDayData](#model-samedaydata)
- [SkipAct](#model-skipact)
- [SkipClientNotify](#model-skipclientnotify)
- [SkipDoorToDoor](#model-skipdoortodoor)
- [SkipEmergencyNotify](#model-skipemergencynotify)
- [SupplierInn](#model-supplierinn)
- [TaxiOffer](#model-taxioffer)
- [TaxiOfferId](#model-taxiofferid)
- [V2ClaimInfo](#model-v2claiminfo)
- [V2CargoItem](#model-v2cargoitem)
- [V2ResponseCargoPoint](#model-v2responsecargopoint)
- [V2ResponseCargoRoutePoints](#model-v2responsecargoroutepoints)
- [VatCodeStrApi](#model-vatcodestrapi)
- [XInternalMoney](#model-xinternalmoney)
- [DefaultError](#model-defaulterror)
- [ClaimCallback](#model-claimcallback)
- [ClaimCallbackPointInfo](#model-claimcallbackpointinfo)
- [DiscoveredRegion](#model-discoveredregion)
- [ClaimCancelInfo](#model-claimcancelinfo)
- [ClaimCancelInfoByOrder](#model-claimcancelinfobyorder)
- [DisposalAvailabilityType](#model-disposalavailabilitytype)
- [ClaimInfoByDraft](#model-claiminfobydraft)
- [ClaimInfoByOrder](#model-claiminfobyorder)
- [CargoOrderInfoByEvent](#model-cargoorderinfobyevent)
- [PerformerContact](#model-performercontact)
- [CargoOrderPointsInfo](#model-cargoorderpointsinfo)
- [CargoOrderPointInfo](#model-cargoorderpointinfo)
- [CreatedCargoOrderInfo](#model-createdcargoorderinfo)

## POST `/v2/claims/callback`
<a id="endpoint-post-v2-claims-callback"></a>

**Короткий опис:** Тестовая ручка для коллбэков

### Метадані

- **Operation ID:** `ClaimsCallback`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | OK | [DefaultError](#model-defaulterror) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/claims/accept`
<a id="endpoint-post-v2-claims-accept"></a>

**Короткий опис:** Подтверждение заявки

Метод подтверждает заявку, если она успешно прошла оценку. После подтверждения заявка перейдет в статус accepted, и сервис запустит процесс поиска исполнителя. Предложение pricing.offer действительно в течение ограниченного времени (10 минут). По истечении этого времени, при попытке подтверждения заказ перейдет в статус failed.

### Метадані

- **Operation ID:** `ClaimsAccept`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `Accept-Language` | `acceptLanguage` | `header` | `string` | так | Предпочитаемый язык ответа |  |

### Тіло запиту

Тело запроса.

- **Схема:** [ClaimsAcceptRequest](#model-claimsacceptrequest)
- **Обов'язкове тіло:** так

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | Заявка подтверждена | [ClaimsAcceptResponse200](#model-claimsacceptresponse200) |
| `404` | Заявка не найдена | [ClaimsAcceptResponse404](#model-claimsacceptresponse404) |
| `409` | Попытка подтвердить заявку, которая не прошла оценку | [ClaimsAcceptResponse409](#model-claimsacceptresponse409) |
| `429` | Слишком много запросов | [ClaimsAcceptResponse429](#model-claimsacceptresponse429) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/claims/cancel`
<a id="endpoint-post-v2-claims-cancel"></a>

**Короткий опис:** Отмена заявки

Метод отменяет подтвержденную заявку. Отменить заявку с использованием этого метода можно до передачи товара курьеру. Далее отмена заказа возможна только через службу поддержки. Отмена заявки может быть платной и бесплатной. Бесплатная отмена доступна до прибытия курьера на точку отправления, платная отмена доступна до начала движения по получению груза курьером. Чтобы узнать тип отмены, используйте операцию получения информации по заявке claims/cancel-info (поле cancel_state). В случае бесплатной отмены заявка перейдет в статус cancelled, в случае платной отмены - в статус cancelled_with_payment.

### Метадані

- **Operation ID:** `ClaimsCancel`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `Accept-Language` | `acceptLanguage` | `header` | `string` | так | Предпочитаемый язык ответа |  |

### Тіло запиту

Тело запроса.

- **Схема:** [ClaimsCancelRequest](#model-claimscancelrequest)
- **Обов'язкове тіло:** так

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | Заявка отменена | [ClaimsCancelResponse200](#model-claimscancelresponse200) |
| `400` | Некорректный запрос | [ClaimsCancelResponse400](#model-claimscancelresponse400) |
| `404` | Заявка не найдена | [ClaimsCancelResponse404](#model-claimscancelresponse404) |
| `409` | Попытка отменить неактуальную версию заявки | [ClaimsCancelResponse409](#model-claimscancelresponse409) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/claims/cancel-info`
<a id="endpoint-post-v2-claims-cancel-info"></a>

**Короткий опис:** Условия отмены

Метод возвращает информацию о возможности отмены. Используйте этот метод для получения информации по заявке, созданной через claims/create .

### Метадані

- **Operation ID:** `ClaimsCancelInfo`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `Accept-Language` | `acceptLanguage` | `header` | `string` | так | Предпочитаемый язык ответа |  |

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | OK | [ClaimsCancelInfoResponse200](#model-claimscancelinforesponse200) |
| `400` | Некорректный запрос | [ClaimsCancelInfoResponse400](#model-claimscancelinforesponse400) |
| `404` | Заявка не найдена | [ClaimsCancelInfoResponse404](#model-claimscancelinforesponse404) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/claims/create`
<a id="endpoint-post-v2-claims-create"></a>

**Короткий опис:** Создание заявки

Метод создает заявку с указанными параметрами в системе Яндекс Доставки. Отправка запроса не означает, что заказ принят в работу. Для доставки в течение дня необходимо в теле запроса заполнить поле same_day_data указать габариты и вес товара. Раздел client_requirements заполнять не нужно. Тариф доставки в течение дня недоступен в России. Результат оценки заказа можно узнать при помощи метода claims/info .

### Метадані

- **Operation ID:** `ClaimsCreate`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `request_id` | `requestID` | `query` | `string` | так | Токен идемпотентности. Допускаются буквы, цифры, другие символы. Чтобы гарантировать уникальность значений, рекомендуем использовать формат uuid и его производные. | minLength: `1`; maxLength: `128` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `Accept-Language` | `acceptLanguage` | `header` | `string` | так | Предпочитаемый язык ответа |  |

### Тіло запиту

Тело запроса.

- **Схема:** [ClaimsCreateRequest](#model-claimscreaterequest)
- **Обов'язкове тіло:** так

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | Ок, заявка создана | [ClaimsCreateResponse200](#model-claimscreateresponse200) |
| `400` | Неверный запрос | [ClaimsCreateResponse400](#model-claimscreateresponse400) |
| `403` | Ошибка идентификации или оплата при получении недоступна | [ClaimsCreateResponse403](#model-claimscreateresponse403) |
| `429` | Слишком много созданных заявок за промежуток времени | [ClaimsCreateResponse429](#model-claimscreateresponse429) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/claims/edit`
<a id="endpoint-post-v2-claims-edit"></a>

**Короткий опис:** Редактирование заявки до подтверждения

Метод изменяет параметры заявки до принятия оффера (до операции claims/accept )

### Метадані

- **Operation ID:** `ClaimsEdit`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `version` | `claimVersion` | `query` | `integer` | так | Версия, с которой идет изменение (int64) |  |
| `Accept-Language` | `acceptLanguage` | `header` | `string` | так | Предпочитаемый язык ответа |  |

### Тіло запиту

Тело запроса.

- **Схема:** [ClaimsEditRequest](#model-claimseditrequest)
- **Обов'язкове тіло:** так

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | Заявка изменена | [ClaimsEditResponse200](#model-claimseditresponse200) |
| `400` | Неправильные параметры заявки | [ClaimsEditResponse400](#model-claimseditresponse400) |
| `403` | Ошибка аутентификации или оплата при получении недоступна | [ClaimsEditResponse403](#model-claimseditresponse403) |
| `404` | Заявка не найдена | [ClaimsEditResponse404](#model-claimseditresponse404) |
| `409` | Конфликт: попытка изменить статус для неактуальной версии или неподходящий статус заявки | [ClaimsEditResponse409](#model-claimseditresponse409) |
| `429` | Слишком много запросов | [ClaimsEditResponse429](#model-claimseditresponse429) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/claims/info`
<a id="endpoint-post-v2-claims-info"></a>

**Короткий опис:** Получение информации по заявке

Метод возвращает основную информацию по заявке: статус, стоимость, возможность бесплатной отмены и пр. Для заявок с услугой "В течение дня" возвращается ответ с полем "same_day_data".

### Метадані

- **Operation ID:** `ClaimsInfo`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |
| `Accept-Language` | `acceptLanguage` | `header` | `string` | так | Предпочитаемый язык ответа |  |

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | Информация по заявке | [ClaimsInfoResponse200](#model-claimsinforesponse200) |
| `400` | Некорректный запрос | [ClaimsInfoResponse400](#model-claimsinforesponse400) |
| `404` | Заявка не найдена | [ClaimsInfoResponse404](#model-claimsinforesponse404) |
| `429` | Слишком много запросов | [ClaimsInfoResponse429](#model-claimsinforesponse429) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## GET `/v2/claims/performer-position`
<a id="endpoint-get-v2-claims-performer-position"></a>

**Короткий опис:** Местоположение курьера

Метод возвращает координаты, скорость и направления движения курьера заявки.

### Метадані

- **Operation ID:** `ClaimsPerformerPosition`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `claim_id` | `claimID` | `query` | `string` | так | ID заявки, полученный на этапе создания заявки | minLength: `32`; maxLength: `64` |
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | Информация о местоположении курьера | [ClaimsPerformerPositionResponse200](#model-claimsperformerpositionresponse200) |
| `404` | Исполнитель или местоположение курьера не найдены | [ClaimsPerformerPositionResponse404](#model-claimsperformerpositionresponse404) |
| `409` | Заявка в неактивном статусе или нет информации об исполнителе | [ClaimsPerformerPositionResponse409](#model-claimsperformerpositionresponse409) |
| `429` | Слишком много запросов | [ClaimsPerformerPositionResponse429](#model-claimsperformerpositionresponse429) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## POST `/v2/driver-voiceforwarding`
<a id="endpoint-post-v2-driver-voiceforwarding"></a>

**Короткий опис:** Телефон курьера

Возвращает номер телефона для звонка курьера, который выполняет заявку в настоящий момент.

### Метадані

- **Operation ID:** `DriverVoiceForwarding`
- **Теги:** `Claims`
- **Логування запиту:** так
- **Логування відповіді:** так

### Параметри запиту

| HTTP назва | Ключ у spec | Де передається | Тип | Обов'язковий | Опис | Обмеження |
|---|---|---|---|---|---|---|
| `X-Vendor-ID` | `customerPublicID` | `header` | `string` | так | Идентификатор (в частности вендора), как заказчика доставки |  |

### Тіло запиту

Тело запроса.

- **Схема:** [DriverVoiceForwardingRequest](#model-drivervoiceforwardingrequest)
- **Обов'язкове тіло:** так

### Відповіді

| HTTP статус | Опис | Схема |
|---|---|---|
| `200` | OK | [DriverVoiceForwardingResponse200](#model-drivervoiceforwardingresponse200) |
| `400` | Некорректный телефон | [DriverVoiceForwardingResponse400](#model-drivervoiceforwardingresponse400) |
| `404` | Заявка или исполнитель заказа не найдены | [DriverVoiceForwardingResponse404](#model-drivervoiceforwardingresponse404) |
| `409` | Заказ завершен | [DriverVoiceForwardingResponse409](#model-drivervoiceforwardingresponse409) |
| `500` | Ошибка сервиса | [DefaultError](#model-defaulterror) |

---

## AddressFullname
<a id="model-addressfullname"></a>

Полный адрес с указанием города, улицы и номера дома. Номер квартиры, подъезда и этаж указывать не нужно.

- **Тип:** `string`
- **Обмеження:** nullable: no
- **Приклад:** `Санкт-Петербург, Большая Монетная улица, 1к1А`

_Скалярний тип або enum без вкладених полів._

## CallbackProperties
<a id="model-callbackproperties"></a>

Параметры уведомления сервера клиента о смене статуса заявки.

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `callback_url` | string | так | URL, который вызывается при смене статусов по заявке. | pattern: `^https?:.*`; nullable: no | https://www.example.com/ |

## CancelInfoCancelState
<a id="model-cancelinfocancelstate"></a>

Условия отмены

- **Тип:** `string`
- **Обмеження:** enum: `free`, `paid`, `unavailable`; nullable: no

- **Можливі значення:** `free`, `paid`, `unavailable`

_Скалярний тип або enum без вкладених полів._

## CancelState
<a id="model-cancelstate"></a>

Статус отмены (платная или бесплатная)

- **Тип:** `string`
- **Обмеження:** enum: `free`, `paid`; nullable: no

- **Можливі значення:** `free`, `paid`

_Скалярний тип або enum без вкладених полів._

## CargoItemSizes
<a id="model-cargoitemsizes"></a>

Габариты товара в метрах. В полях следует передавать актуальные значения.

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `height` | number | так | Высота в метрах | minimum: `0`; maximum: `500`; nullable: no |  |
| `length` | number | так | Длина в метрах | minimum: `0`; maximum: `500`; nullable: no |  |
| `width` | number | так | Ширина в метрах | minimum: `0`; maximum: `500`; nullable: no |  |

## CargoOptions
<a id="model-cargooptions"></a>

Список дополнительных опций тарифа.

- **Тип:** `array`

- **Елементи масиву:** string

## CargoPointAddress
<a id="model-cargopointaddress"></a>

Адрес точки

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `building` | string | ні | Строение |  | 23к1А |
| `building_name` | string | ні | Название апартаментов (здания) |  | БЦ На Большой Монетной |
| `city` | string | ні | Город |  | Санкт-Петербург |
| `cityID` | string | ні | LocalityID для тезкора - дорисовываем по координатам на этапе реквеста
ATTENTION этого поля нет в спеке -  оно нужно для дорисовки города в юнитах с зависимостями
до адаптера, который уже это форвардит в пре-чекаут |  | 1 |
| `comment` | string | ні | Комментарий для курьера. | maxLength: `7000` | Домофон не работает |
| `coordinates` | array<number> | так | ATTENTION - в оригинальной спеке на создание, это поле не обязательно. TODO: рассмотреть необязательность этого поля и поиск точки по аддресу Координаты точек в виде массива из двух вещественных чисел: долгота, широта — именно в таком порядке. Указываются округленные значения координат. | minItems: `2`; maxItems: `2` |  |
| `country` | string | ні | Страна |  | Россия |
| `description` | string | ні | Географическая область, уточняющая краткий адрес до глобального соответствия |  | Санкт-Петербург, Россия |
| `door_code` | string | ні | Код домофона |  | 169 |
| `door_code_extra` | string | ні | Дополнительные указания по домофонам |  | код на вход во двор |
| `doorbell_name` | string | ні | Имя на дверном звонке |  | Магидович |
| `fullname` | [AddressFullname](#model-addressfullname) | так |  |  |  |
| `porch` | string | ні | Подъезд (может быть A) |  | A |
| `sflat` | string | ні | Квартира |  | 1 |
| `sfloor` | string | ні | Этаж |  | 1 |
| `shortname` | string | ні | Краткий адрес в пределах города (как на Таксометре) |  | Большая Монетная улица, 1к1А |
| `street` | string | ні | Улица |  | Большая Монетная улица |
| `uri` | string | ні | URI геообъекта на картах |  | ymapsbm1://geo?ll=38.805%2C55.084 |

## CargoPointSkipConfirmation
<a id="model-cargopointskipconfirmation"></a>

Пропускать подтверждение по смс в данной точке

- **Тип:** `boolean`
- **Приклад:** `False`

_Скалярний тип або enum без вкладених полів._

## CargoType
<a id="model-cargotype"></a>

Тип (размер) кузова для грузового тарифа. Возможные значения:

- **Тип:** `string`
- **Обмеження:** enum: `van`, `lcv_m`, `lcv_l`, `lcv_xl`

- **Можливі значення:** `van`, `lcv_m`, `lcv_l`, `lcv_xl`

_Скалярний тип або enum без вкладених полів._

## ClaimId
<a id="model-claimid"></a>

Идентификатор(ID) заявки, полученный на этапе создания заявки

- **Тип:** `string`
- **Обмеження:** minLength: `32`; maxLength: `64`; nullable: no
- **Приклад:** `741cedf82cd464fa6fa16d87155c636`

_Скалярний тип або enum без вкладених полів._

## ClaimPointId
<a id="model-claimpointid"></a>

Целочисленный идентификатор точки (int64), генерируемый на стороне Яндекс Доставки. Содержится в поле route_points[].id. Применимо к точкам с типом source, destination, return.

- **Тип:** `integer`

_Скалярний тип або enum без вкладених полів._

## ClaimPricing
<a id="model-claimpricing"></a>

Информация о стоимости заказа

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `currency` | string | ні | Трехзначный код валюты, в которой ведется расчет |  | RUB |
| `currency_rules` | [CurrencyRules](#model-currencyrules) | ні |  |  |  |
| `final_price` | [Money](#model-money) | ні |  |  |  |
| `final_pricing_calc_id` | string | ні | Идентификатор расчета стоимости |  | example |
| `offer` | [TaxiOffer](#model-taxioffer) | ні |  |  |  |

## ClaimStatus
<a id="model-claimstatus"></a>

Статус заявки. Подробнее см. в разделе Статусная модель

- **Тип:** `string`
- **Обмеження:** enum: `new`, `estimating`, `estimating_failed`, `ready_for_approval`, `accepted`, `performer_lookup`, `performer_draft`, `performer_found`, `performer_not_found`, `pickup_arrived`, `ready_for_pickup_confirmation`, `pickuped`, `delivery_arrived`, `ready_for_delivery_confirmation`, `delivered`, `delivered_finish`, `returning`, `return_arrived`, `ready_for_return_confirmation`, `returned`, `returned_finish`, `failed`, `cancelled`, `cancelled_with_payment`, `cancelled_by_taxi`, `cancelled_with_items_on_hands`; nullable: no

- **Можливі значення:** `new`, `estimating`, `estimating_failed`, `ready_for_approval`, `accepted`, `performer_lookup`, `performer_draft`, `performer_found`, `performer_not_found`, `pickup_arrived`, `ready_for_pickup_confirmation`, `pickuped`, `delivery_arrived`, `ready_for_delivery_confirmation`, `delivered`, `delivered_finish`, `returning`, `return_arrived`, `ready_for_return_confirmation`, `returned`, `returned_finish`, `failed`, `cancelled`, `cancelled_with_payment`, `cancelled_by_taxi`, `cancelled_with_items_on_hands`

_Скалярний тип або enum без вкладених полів._

## ClaimWarning
<a id="model-claimwarning"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [ClaimWarningCodeApi](#model-claimwarningcodeapi) | так |  |  |  |
| `message` | string | ні | Описание предупреждения |  | предупреждение |
| `source` | [ClaimWarningSourceApi](#model-claimwarningsourceapi) | так |  |  |  |

## ClaimWarningCodeApi
<a id="model-claimwarningcodeapi"></a>

Тип предупреждения:

- **Тип:** `string`
- **Обмеження:** nullable: no
- **Приклад:** `not_fit_in_car`

_Скалярний тип або enum без вкладених полів._

## ClaimWarningSourceApi
<a id="model-claimwarningsourceapi"></a>

Источник предупреждения:

- **Тип:** `string`
- **Обмеження:** nullable: no
- **Приклад:** `client_requirements`

_Скалярний тип або enum без вкладених полів._

## ClaimsAcceptRequest
<a id="model-claimsacceptrequest"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `version` | integer | так | Версия заявки. Изменяется после редактирования заявки (int64) |  |  |

## ClaimsAcceptResponse200
<a id="model-claimsacceptresponse200"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `id` | [ClaimId](#model-claimid) | так |  |  |  |
| `skip_client_notify` | boolean | так |  |  |  |
| `status` | [ClaimStatus](#model-claimstatus) | так |  |  |  |
| `user_request_revision` | string | так | Текущая версия изменений в заявке, переданная пользователем | nullable: no | example |
| `version` | integer | так | Версия заявки из запроса (int64) |  |  |
| `order_id` | string | так | ATTENTION этого поля нет в спеке -  оно нужно для автоматизации тестов | format: `uuid`; nullable: no |  |

## ClaimsAcceptResponse404
<a id="model-claimsacceptresponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так |  | nullable: no | Заявка не найдена |

## ClaimsAcceptResponse409
<a id="model-claimsacceptresponse409"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [CA409Code](#model-ca409code) | так |  |  |  |
| `message` | string | так |  | nullable: no | Недопустимое действие над заявкой |

## CA409Code
<a id="model-ca409code"></a>

- **Тип:** `string`
- **Обмеження:** enum: `unknown_error`, `inappropriate_status`, `invalid_post_payment`, `old_version`, `offer_expired`, `state_mismatch`, `offer_already_used`; nullable: no

- **Можливі значення:** `unknown_error`, `inappropriate_status`, `invalid_post_payment`, `old_version`, `offer_expired`, `state_mismatch`, `offer_already_used`

_Скалярний тип або enum без вкладених полів._

## ClaimsAcceptResponse429
<a id="model-claimsacceptresponse429"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `too_many_requests`; nullable: no |  |
| `message` | string | так |  | nullable: no | Слишком много запросов |

## ClaimsCancelInfoResponse200
<a id="model-claimscancelinforesponse200"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## ClaimsCancelInfoResponse400
<a id="model-claimscancelinforesponse400"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `bad_request`; nullable: no |  |
| `message` | string | так |  | nullable: no | Неправильное тело запроса |

## ClaimsCancelInfoResponse404
<a id="model-claimscancelinforesponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так |  | nullable: no | Заявка не найдена |

## ClaimsCancelRequest
<a id="model-claimscancelrequest"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `cancel_state` | [CancelState](#model-cancelstate) | так |  |  |  |
| `version` | integer | так | Версия отменяемой заявки (int64) |  |  |

## ClaimsCancelResponse200
<a id="model-claimscancelresponse200"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `id` | [ClaimId](#model-claimid) | так |  |  |  |
| `skip_client_notify` | boolean | так |  |  |  |
| `status` | [ClaimStatus](#model-claimstatus) | так |  |  |  |
| `user_request_revision` | string | так | Текущая версия изменений в заявке, переданная пользователем | nullable: no | example |
| `version` | integer | так | Версия заявки из запроса (int64) |  |  |

## ClaimsCancelResponse400
<a id="model-claimscancelresponse400"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `bad_request`; nullable: no |  |
| `message` | string | так |  | nullable: no | Неправильное тело запроса |

## ClaimsCancelResponse404
<a id="model-claimscancelresponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так |  | nullable: no | Заявка не найдена |

## ClaimsCancelResponse409
<a id="model-claimscancelresponse409"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [CC409Code](#model-cc409code) | так |  |  |  |
| `message` | string | так |  | nullable: no | Недопустимое действие над заявкой |

## CC409Code
<a id="model-cc409code"></a>

- **Тип:** `string`
- **Обмеження:** enum: `unknown_error`, `inappropriate_status`, `free_cancel_is_unavailable`, `state_mismatch`; nullable: no

- **Можливі значення:** `unknown_error`, `inappropriate_status`, `free_cancel_is_unavailable`, `state_mismatch`

_Скалярний тип або enum без вкладених полів._

## ClaimsCreateRequest
<a id="model-claimscreaterequest"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `auto_accept` | boolean | ні | Включить автоматическое подтверждение заявки после создания. Для использования данной опции требуется согласование менеджера |  |  |
| `callback_properties` | [CallbackProperties](#model-callbackproperties) | ні |  |  |  |
| `client_requirements` | [ClientRequirements](#model-clientrequirements) | ні |  |  |  |
| `comment` | string | ні | Комментарий к заказу | maxLength: `7000` | Ресторан |
| `due` | [Due](#model-due) | ні |  |  |  |
| `emergency_contact` | [ContactWithPhone](#model-contactwithphone) | ні |  |  |  |
| `items` | array<[V2CargoItem](#model-v2cargoitem)> | так | Параметры товаров | minItems: `1` |  |
| `offer_payload` | string | ні | Payload, полученный методом offers/calculate |  | asjdijasDKL;ahsdfljhlkjhasF;HS;Ldjf;ljloshf |
| `optional_return` | [OptionalReturn](#model-optionalreturn) | ні |  |  |  |
| `referral_source` | string | ні | Источник заявки (можно передать наименование CMS, из которой создается запрос) |  | bitrix |
| `route_points` | [RequestCargoRoutePoints](#model-requestcargoroutepoints) | так |  |  |  |
| `same_day_data` | [SameDayData](#model-samedaydata) | ні |  |  |  |
| `shipping_document` | string | ні | Сопроводительные документы |  | example |
| `skip_act` | [SkipAct](#model-skipact) | ні |  |  |  |
| `skip_client_notify` | [SkipClientNotify](#model-skipclientnotify) | ні |  |  |  |
| `skip_door_to_door` | [SkipDoorToDoor](#model-skipdoortodoor) | ні |  |  |  |
| `skip_emergency_notify` | [SkipEmergencyNotify](#model-skipemergencynotify) | ні |  |  |  |

## ClaimsCreateResponse200
<a id="model-claimscreateresponse200"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## ClaimsCreateResponse400
<a id="model-claimscreateresponse400"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [CC400Code](#model-cc400code) | так |  |  |  |
| `message` | string | так |  | nullable: no | Неправильное тело запроса |

## CC400Code
<a id="model-cc400code"></a>

- **Тип:** `string`
- **Обмеження:** enum: `unknown_error`, `validation_error`, `sdd_items_without_parameters_forbidden`, `items_without_parameters_forbidden`, `address_too_far`, `address_not_found`, `bad_request`, `invalid_post_payment`, `sdd_client_requirements_forbidden`, `invalid_delivery_interval`, `wrong_pickup_code_format`, `wrong_pickup_code_usage`, `unknown_zone`, `invalid_time_intervals`, `unsupported_points_count`, `invalid_phone_incorrect_symbol`, `invalid_phone_must_start_plus_symbol`, `country_phone_code_not_supported`, `invalid_phone_size_incorrect`, `item_source_point_not_found`, `item_destination_point_not_found`, `invalid_destination_point`, `due_in_past`, `delay_too_long`, `external_order_id_not_allowed`, `address_outside_delivery_zone`, `invalid_buyout_point_type`, `payment_on_delivery_missed`, `payment_on_delivery_invalid_request`, `max_order_cost_exceeded`, `invalid_post_payment_payment_method`, `invalid_buyout_payment_method`, `invalid_source_point`, `invalid_point_phone`, `invalid_item_destination_point`, `invalid_item_source_point`, `different_cost_currencies`, `no_input_point`, `custom_context_in_bad_format`; nullable: no

- **Можливі значення:** `unknown_error`, `validation_error`, `sdd_items_without_parameters_forbidden`, `items_without_parameters_forbidden`, `address_too_far`, `address_not_found`, `bad_request`, `invalid_post_payment`, `sdd_client_requirements_forbidden`, `invalid_delivery_interval`, `wrong_pickup_code_format`, `wrong_pickup_code_usage`, `unknown_zone`, `invalid_time_intervals`, `unsupported_points_count`, `invalid_phone_incorrect_symbol`, `invalid_phone_must_start_plus_symbol`, `country_phone_code_not_supported`, `invalid_phone_size_incorrect`, `item_source_point_not_found`, `item_destination_point_not_found`, `invalid_destination_point`, `due_in_past`, `delay_too_long`, `external_order_id_not_allowed`, `address_outside_delivery_zone`, `invalid_buyout_point_type`, `payment_on_delivery_missed`, `payment_on_delivery_invalid_request`, `max_order_cost_exceeded`, `invalid_post_payment_payment_method`, `invalid_buyout_payment_method`, `invalid_source_point`, `invalid_point_phone`, `invalid_item_destination_point`, `invalid_item_source_point`, `different_cost_currencies`, `no_input_point`, `custom_context_in_bad_format`

_Скалярний тип або enum без вкладених полів._

## ClaimsCreateResponse403
<a id="model-claimscreateresponse403"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `buyout_disabled`, `payment_on_delivery_disabled`, `forbidden_by_antifake`; nullable: no |  |
| `message` | string | так |  | nullable: no | Неправильное тело запроса |

## ClaimsCreateResponse429
<a id="model-claimscreateresponse429"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `too_many_requests`; nullable: no |  |
| `message` | string | так |  | nullable: no | Слишком много запросов |

## ClaimsEditRequest
<a id="model-claimseditrequest"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## ClaimsEditResponse200
<a id="model-claimseditresponse200"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## ClaimsEditResponse400
<a id="model-claimseditresponse400"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `validation_error`, `sdd_items_without_parameters_forbidden`, `items_without_parameters_forbidden`, `delay_too_long`, `address_not_found`, `bad_request`, `unknown_zone`, `too_much_claim_edits`, `invalid_destination_point`, `invalid_delivery_interval`, `due_in_past`, `invalid_phone_size_incorrect`, `country_phone_code_not_supported`, `invalid_phone_must_start_plus_symbol`, `invalid_phone_incorrect_symbol`, `item_source_point_not_found`, `item_destination_point_not_found`, `unsupported_points_count`, `address_outside_delivery_zone`, `invalid_buyout_point_type`, `payment_on_delivery_missed`, `payment_on_delivery_invalid_request`, `max_order_cost_exceeded`, `invalid_post_payment_payment_method`, `invalid_buyout_payment_method`, `invalid_point_phone`, `invalid_source_point`, `no_input_point`, `wrong_pickup_code_usage`; nullable: no |  |
| `message` | string | так |  | nullable: no | Неправильное тело запроса |

## ClaimsEditResponse403
<a id="model-claimseditresponse403"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `buyout_disabled`, `payment_on_delivery_disabled`; nullable: no |  |
| `message` | string | так |  | nullable: no | Оплата при получении недоступна |

## ClaimsEditResponse404
<a id="model-claimseditresponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так |  | nullable: no | Заявка не найдена |

## ClaimsEditResponse409
<a id="model-claimseditresponse409"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [CE409Code](#model-ce409code) | так |  |  |  |
| `message` | string | так |  | nullable: no | Недопустимое действие над заявкой |

## CE409Code
<a id="model-ce409code"></a>

- **Тип:** `string`
- **Обмеження:** enum: `unknown_error`, `old_version`, `inappropriate_status`, `state_mismatch`; nullable: no

- **Можливі значення:** `unknown_error`, `old_version`, `inappropriate_status`, `state_mismatch`

_Скалярний тип або enum без вкладених полів._

## ClaimsEditResponse429
<a id="model-claimseditresponse429"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `too_many_requests`; nullable: no |  |
| `message` | string | так |  | nullable: no | Слишком много запросов |

## ClaimsInfoResponse200
<a id="model-claimsinforesponse200"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## ClaimsInfoResponse400
<a id="model-claimsinforesponse400"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `bad_request`; nullable: no |  |
| `message` | string | так |  | nullable: no | Неправильное тело запроса |

## ClaimsInfoResponse404
<a id="model-claimsinforesponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так |  | nullable: no | Заявка не найдена |

## ClaimsInfoResponse429
<a id="model-claimsinforesponse429"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `too_many_requests`; nullable: no |  |
| `message` | string | так |  | nullable: no | Слишком много запросов |

## PerformerPosition
<a id="model-performerposition"></a>

Расширенный формат геопозиции курьера

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `accuracy` | number | ні | Точность GPS. Пока запрещена к передаче т.к. не решили с единицами измерения. |  |  |
| `direction` | number | ні | Направление. Угол от 0 градусов до 360 градусов от направления на север, по часовой стрелке. 0 - север, 90 - восток, 180 - юг, 270 - запад. |  |  |
| `lat` | number | так | Широта | minimum: `-90`; maximum: `90`; nullable: no |  |
| `lon` | number | так | Долгота | minimum: `-180`; maximum: `180`; nullable: no |  |
| `speed` | number | ні | Средняя скорость, в м/с |  |  |
| `timestamp` | integer | так | Время снятия сигнала GPS, unix-time | nullable: no |  |

## ClaimsPerformerPositionResponse200
<a id="model-claimsperformerpositionresponse200"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `position` | [PerformerPosition](#model-performerposition) | так |  |  |  |
| `route_points` | array<[PointWithSharingLink](#model-pointwithsharinglink)> | ні | Точки маршрута со ссылками на отслеживание |  |  |

## ClaimsPerformerPositionResponse404
<a id="model-claimsperformerpositionresponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так |  | nullable: no | Заявка не найдена |

## ClaimsPerformerPositionResponse409
<a id="model-claimsperformerpositionresponse409"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [CPP409Code](#model-cpp409code) | так |  |  |  |
| `message` | string | так |  | nullable: no | Недопустимое действие над заявкой |

## CPP409Code
<a id="model-cpp409code"></a>

- **Тип:** `string`
- **Обмеження:** enum: `unknown_error`, `unknown_performer_position`, `inappropriate_status`; nullable: no

- **Можливі значення:** `unknown_error`, `unknown_performer_position`, `inappropriate_status`

_Скалярний тип або enum без вкладених полів._

## ClaimsPerformerPositionResponse429
<a id="model-claimsperformerpositionresponse429"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`, `too_many_requests`; nullable: no |  |
| `message` | string | так |  | nullable: no | Слишком много запросов |

## ClientOrderId
<a id="model-clientorderid"></a>

Внешний идентификатор клиентского заказа

- **Тип:** `string`
- **Приклад:** `100`

_Скалярний тип або enum без вкладених полів._

## ClientRequirements
<a id="model-clientrequirements"></a>

Требования от клиента, указанные при создании или редактировании заявки

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `cargo_loaders` | integer | ні | Число грузчиков для грузового тарифа. Возможные значения: 0, 1, 2. | minimum: `0` |  |
| `cargo_options` | [CargoOptions](#model-cargooptions) | ні |  |  |  |
| `cargo_type` | [CargoType](#model-cargotype) | ні |  |  |  |
| `pro_courier` | boolean | ні | Включить опцию "Профи" для тарифов "Экспресс" и "Курьер". Поиск исполнителя будет происходить только среди опытных курьеров. |  |  |
| `rental_duration` | integer | ні | Время аренды, которое планирует клиент. Указывается в минутах. Указывайте этот параметр только для почасового тарифа |  |  |
| `taxi_class` | string | ні | Тариф доставки. Возможные значения: courier, express, cargo
ATTENTION - в оригинальной спеке это поле обязательно. для интегратора ввели его не обязательным
по дефолту считаем express | nullable: no | express |

## ContactOnPoint
<a id="model-contactonpoint"></a>

Информация о контактном лице

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `email` | string | ні | Email — обязательный параметр для точек с типом source и return |  | example@yandex.ru |
| `name` | string | так | Имя контактного лица | nullable: no | Морти |
| `phone` | string | так | Телефон контактного лица | nullable: no | 79099999998 |
| `phone_additional_code` | string | ні | Добавочный номер для звонка курьера |  | 602 17 500 |

## ContactWithPhone
<a id="model-contactwithphone"></a>

Информация о контактном лице с номером телефона

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `name` | string | так | Имя контактного лица | nullable: no | Рик |
| `phone` | string | так | Телефон контактного лица | nullable: no | 79826810246 |
| `phone_additional_code` | string | ні | Добавочный номер для звонка курьера |  | 602 17 500 |

## CorpClientId
<a id="model-corpclientid"></a>

Идентификатор корпоративного клиента Яндекс Доставки (из OAuth-токена)

- **Тип:** `string`
- **Обмеження:** minLength: `32`; maxLength: `32`
- **Приклад:** `cd8cc018bde34597932855e3cfdce927`

_Скалярний тип або enum без вкладених полів._

## CreateRequestPaymentOnDelivery
<a id="model-createrequestpaymentondelivery"></a>

Информация по оплате при получении (актуально для оплаты при получении)

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `customer` | [RequestCustomerFiscalization](#model-requestcustomerfiscalization) | ні |  |  |  |
| `payment_method` | [PaymentMethod](#model-paymentmethod) | так |  |  |  |

## Currency
<a id="model-currency"></a>

Трехзначный код валюты, в которой ведется расчет

- **Тип:** `string`
- **Обмеження:** minLength: `3`; maxLength: `3`; nullable: no
- **Приклад:** `RUB`

_Скалярний тип або enum без вкладених полів._

## CurrencyRules
<a id="model-currencyrules"></a>

Правила отображения валюты

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [Currency](#model-currency) | так |  |  |  |
| `sign` | string | ні | Символ валюты |  | ₽ |
| `template` | string | так | Шаблон для отображения валюты | nullable: no | $VALUE$ $SIGN$$CURRENCY$ |
| `text` | string | так | Сокращенное наименование валюты | nullable: no | руб. |

## CustomerFiscalization
<a id="model-customerfiscalization"></a>

Информация о клиенте(получателе)

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `email` | string | ні | Электронная почта пользователя. Если не указано, будет использована почта получателя из точки назначения |  | example@yandex.ru |
| `full_name` | string | ні | Для юридического лица — название организации, для ИП и физического лица — ФИО |  | Морти |
| `inn` | [Inn](#model-inn) | ні |  |  |  |
| `phone` | string | ні | Телефон пользователя в формате +X XXX XXX XX XX. Если не указано, будет использован телефон получателя из точки назначения |  | 79000000000 |

## DriverVoiceForwardingRequest
<a id="model-drivervoiceforwardingrequest"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `claim_id` | [ClaimId](#model-claimid) | так |  |  |  |
| `point_id` | [ClaimPointId](#model-claimpointid) | ні |  |  |  |

## DriverVoiceForwardingResponse200
<a id="model-drivervoiceforwardingresponse200"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## DriverVoiceForwardingResponse400
<a id="model-drivervoiceforwardingresponse400"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так | Код ошибки | enum: `unknown_error`, `invalid_point_phone`; nullable: no |  |
| `message` | string | так | Описание ошибки | nullable: no | Некорректный номер |

## DriverVoiceForwardingResponse404
<a id="model-drivervoiceforwardingresponse404"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так | Код ошибки | enum: `unknown_error`, `not_found`; nullable: no |  |
| `message` | string | так | Описание ошибки | nullable: no | Заявка не найдена |

## DriverVoiceForwardingResponse409
<a id="model-drivervoiceforwardingresponse409"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | [DVF409Code](#model-dvf409code) | так |  |  |  |
| `message` | string | так | Описание ошибки | nullable: no | Недопустимое действие над заявкой |

## DVF409Code
<a id="model-dvf409code"></a>

- **Тип:** `string`
- **Обмеження:** enum: `unknown_error`, `inappropriate_status`; nullable: no

- **Можливі значення:** `unknown_error`, `inappropriate_status`

_Скалярний тип або enum без вкладених полів._

## Due
<a id="model-due"></a>

Желаемое время прибытия исполнителя на точку А (source). В РФ отложить расчетное время прибытия исполнителя можно: - на 30-240 минут от текущего момента – для тарифа express ; - на пять суток от текущего момента – для тарифа cargo .

- **Тип:** `string`
- **Обмеження:** format: `date-time`; nullable: yes
- **Приклад:** `2020-01-01T00:00:00.000Z`

_Скалярний тип або enum без вкладених полів._

## Eta
<a id="model-eta"></a>

Расчетное время выполнения заказа в минутах (int64)

- **Тип:** `integer`

_Скалярний тип або enum без вкладених полів._

## ExpectedVisitInterval
<a id="model-expectedvisitinterval"></a>

Временной интервал посещения курьером точки согласно выбранному офферу

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `from` | string | так | Начало интервала | format: `date-time`; nullable: no | 2020-01-01T00:00:00.000Z |
| `to` | string | так | Окончание интервала | format: `date-time`; nullable: no | 2020-01-02T00:00:00.000Z |

## ExternalOrderCost
<a id="model-externalordercost"></a>

Стоимость внешнего заказа, привязанного к точке

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `currency` | string | так | Валюта | nullable: no | RUB |
| `currency_sign` | string | так | Знак валюты | nullable: no | ₽ |
| `value` | string | так | Стоимость | nullable: no | 100 |

## HumanErrorMessage
<a id="model-humanerrormessage"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | nullable: no | some_error |
| `message` | string | так |  | nullable: no | Some error |

## Inn
<a id="model-inn"></a>

ИНН пользователя (10 или 12 цифр)

- **Тип:** `string`
- **Обмеження:** pattern: `^[A-Z0-9\\-]+$`
- **Приклад:** `3664069397`

_Скалярний тип або enum без вкладених полів._

## InvoiceLink
<a id="model-invoicelink"></a>

Ссылка на чек

- **Тип:** `string`
- **Приклад:** `https://ofd.yandex.ru/vaucher/0005312316002718/9410/2604520024`

_Скалярний тип або enum без вкладених полів._

## ItemArticle
<a id="model-itemarticle"></a>

Артикул товара. Должен быть уникальным для товаров, передаваемых из одной точки.

- **Тип:** `string`
- **Приклад:** `20ML50OWKY4FC86`

_Скалярний тип або enum без вкладених полів._

## ItemFiscalization
<a id="model-itemfiscalization"></a>

Информация по фискализации (актуально для оплаты при получении)

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `article` | [ItemArticle](#model-itemarticle) | ні |  |  |  |
| `excise` | [Money](#model-money) | ні |  |  |  |
| `item_type` | [ItemType](#model-itemtype) | ні |  |  |  |
| `mark` | [ItemMark](#model-itemmark) | ні |  |  |  |
| `supplier_inn` | [SupplierInn](#model-supplierinn) | ні |  |  |  |
| `vat_code_str` | [VatCodeStrApi](#model-vatcodestrapi) | ні |  |  |  |

## ItemMark
<a id="model-itemmark"></a>

Уникальный код товара (КИЗ). Актуален для РФ. Если товары имеют уникальный код, то на каждый товар необходимо создать отдельный блок

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так | Код маркировки товара в соответствии с форматом kind | nullable: no | 444D00000000003741 |
| `kind` | string | так | Тип маркировки. Возможные значения: | nullable: no | gs1_data_matrix_base64 |

## ItemType
<a id="model-itemtype"></a>

Тип наименования: товар или услуга. Значение по умолчанию: product

- **Тип:** `string`
- **Обмеження:** enum: `product`, `service`

- **Можливі значення:** `product`, `service`

_Скалярний тип або enum без вкладених полів._

## MatchedCar
<a id="model-matchedcar"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `cargo_loaders` | integer | ні | Требуемое число грузчиков (int64) | minimum: `0` |  |
| `cargo_type` | string | ні | Тип кузова |  | lcv_m |
| `cargo_type_int` | integer | ні | Тип кузова (int64) |  |  |
| `client_taxi_class` | string | ні | Клиентский тариф |  | cargo |
| `door_to_door` | boolean | ні | Опция "от двери до двери" для тарифа "Экспресс" |  |  |
| `pro_courier` | boolean | ні | Включить опцию "Профи" для тарифов "Экспресс" и "Курьер". Поиск исполнителя будет происходить только среди опытных курьеров. |  |  |
| `taxi_class` | string | так | Тариф доставки. Возможные значения: courier, express, cargo | nullable: no | express |

## Money
<a id="model-money"></a>

Стоимость доставки в формате десятичной дроби Decimal(18, 4)

- **Тип:** `string`
- **Обмеження:** pattern: `^-?[0-9]{1,14}(\.[0-9]{0,4})?$`
- **Приклад:** `12.5`

_Скалярний тип або enum без вкладених полів._

## OptionalReturn
<a id="model-optionalreturn"></a>

Отключить возврат товаров в случае отмены заказа.

- **Тип:** `boolean`
- **Приклад:** `False`

_Скалярний тип або enum без вкладених полів._

## PaymentComplete
<a id="model-paymentcomplete"></a>

Признак оплаты заказа

- **Тип:** `boolean`

_Скалярний тип або enum без вкладених полів._

## PaymentId
<a id="model-paymentid"></a>

Идентификатор оплаты

- **Тип:** `string`
- **Обмеження:** format: `uuid`
- **Приклад:** `123e4567-e89b-12d3-a456-426614174000`

_Скалярний тип або enum без вкладених полів._

## PaymentMethod
<a id="model-paymentmethod"></a>

Выбранный тип оплаты. card - оплата картой; cash - оплата наличными (пока недоступна);

- **Тип:** `string`
- **Обмеження:** enum: `card`, `cash`; nullable: no

- **Можливі значення:** `card`, `cash`

_Скалярний тип або enum без вкладених полів._

## PerformerInfo
<a id="model-performerinfo"></a>

Информация о курьере

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `car_color` | string | ні | Цвет машины |  | красный |
| `car_color_hex` | string | ні | RGB-код цвета машины |  | FF00000 |
| `car_model` | string | ні | Модель машины |  | Hyundai Solaris |
| `car_number` | string | ні | Номер машины |  | А100РА100 |
| `courier_name` | string | так | Имя курьера, доставляющего посылку | nullable: no | Личность |
| `legal_name` | string | так | Данные о юридическом лице, которое осуществляет доставку | nullable: no | ИП Птичья личность |
| `transport_type` | string | ні | Тип транспорта курьера |  | car |

## PickupCode
<a id="model-pickupcode"></a>

Код выдачи посылки курьеру. Курьеру потребуется ввести этот код, чтобы подтвердить, что он забрал посылку. Для этого необходимо, чтобы ваши сотрудники на точке выдачи имели возможность назвать этот код курьеру. Актуально для точки с типом 'source'. Формат кода: 6 цифр | Код выдачи товара (ПВЗ)

- **Тип:** `string`
- **Приклад:** `893422`

_Скалярний тип або enum без вкладених полів._

## PointType
<a id="model-pointtype"></a>

Тип точки:

- **Тип:** `string`
- **Обмеження:** enum: `source`, `destination`, `return`; nullable: no

- **Можливі значення:** `source`, `destination`, `return`

_Скалярний тип або enum без вкладених полів._

## PointVisitStatus
<a id="model-pointvisitstatus"></a>

Статус посещения точки:

- **Тип:** `string`
- **Обмеження:** enum: `pending`, `arrived`, `visited`, `skipped`; nullable: no

- **Можливі значення:** `pending`, `arrived`, `visited`, `skipped`

_Скалярний тип або enum без вкладених полів._

## PointVisitTime
<a id="model-pointvisittime"></a>

Информация о времени посещения точки

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `actual` | string | ні | Фактическое время посещения точки. Заполняется только для посещенных точек. | format: `date-time`; nullable: yes | 2025-01-01T00:00:00.000Z |
| `expected` | string | ні | Расчетное время посещения. Может быть заполнено только для непосещенных точек. | format: `date-time`; nullable: yes | 2025-01-01T00:00:00.000Z |
| `expected_waiting_time_sec` | integer | ні | Расчетное время ожидания в точке. (int64) |  |  |

## PointWithSharingLink
<a id="model-pointwithsharinglink"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `id` | integer | так | Целочисленный идентификатор точки (int64) | nullable: no |  |
| `sharing_link` | string | ні | Ссылка для отслеживания маршрута. Доступна только для точек с типом 'destination' |  | example |
| `type` | [PointType](#model-pointtype) | так |  |  |  |
| `visit_order` | integer | так | Порядок посещения точки (нумерация начинается с 1) (int64) | nullable: no |  |

## RequestBuyout
<a id="model-requestbuyout"></a>

Информация по выкупу товара курьером в точке отправления (актуально, если для всех точек назначения в маршруте включена оплата при получении).

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `payment_method` | [PaymentMethod](#model-paymentmethod) | так |  |  |  |

## RequestCargoRoutePoints
<a id="model-requestcargoroutepoints"></a>

Информация по точкам маршрута

- **Тип:** `array`
- **Обмеження:** minItems: `2`; maxItems: `300`

- **Елементи масиву:** [RequestPoint](#model-requestpoint)

## RequestCustomerFiscalization
<a id="model-requestcustomerfiscalization"></a>

Информация о получателе

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `email` | string | ні | Электронная почта пользователя в формате example@yandex.ru. Если не указано, будет использована почта получателя из точки назначения |  | example@yandex.ru |
| `inn` | [Inn](#model-inn) | ні |  |  |  |
| `phone` | string | ні | Телефон пользователя в формате +X XXX XXX XX XX. Если не указано, будет использован телефон получателя из точки |  | 79000000000 |

## RequestPoint
<a id="model-requestpoint"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `address` | [CargoPointAddress](#model-cargopointaddress) | так |  |  |  |
| `buyout` | [RequestBuyout](#model-requestbuyout) | ні |  |  |  |
| `contact` | [ContactOnPoint](#model-contactonpoint) | так |  |  |  |
| `external_order_cost` | [ExternalOrderCost](#model-externalordercost) | ні |  |  |  |
| `external_order_id` | string | ні | Номер заказа из системы клиента. Передается для точки с типом destination | maxLength: `512` | 100 |
| `leave_under_door` | boolean | ні | Оставить посылку у двери |  |  |
| `meet_outside` | boolean | ні | Курьера встретят на улице у подъезда |  |  |
| `no_door_call` | boolean | ні | Не звонить в дверь |  |  |
| `payment_on_delivery` | [CreateRequestPaymentOnDelivery](#model-createrequestpaymentondelivery) | ні |  |  |  |
| `pickup_code` | [PickupCode](#model-pickupcode) | ні |  |  |  |
| `point_id` | integer | так | Целочисленный идентификатор точки (int64), уникальна в рамках создания заявки | nullable: no |  |
| `should_notify_on_order_readiness` | boolean | ні | Укажите этот параметр равным true , чтобы использовать метод Готовность заказа к выдаче для уведомления курьера о готовности заказа. Доступно только для точки отправления | default: `False` | False |
| `skip_confirmation` | [CargoPointSkipConfirmation](#model-cargopointskipconfirmation) | ні |  |  |  |
| `type` | [PointType](#model-pointtype) | так |  |  |  |
| `visit_order` | integer | так | Порядок посещения точки (нумерация начинается с 1) (int64) | nullable: no |  |

## ResponsePaymentOnDelivery
<a id="model-responsepaymentondelivery"></a>

Параметры оплаты при получении
ATTENTION - в оригинальной спеке нет поля cost. но оно нужно чтобы смерджить спеки некоторых ручек

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `client_order_id` | [ClientOrderId](#model-clientorderid) | ні |  |  |  |
| `cost` | [XInternalMoney](#model-xinternalmoney) | ні |  |  |  |
| `customer` | [CustomerFiscalization](#model-customerfiscalization) | ні |  |  |  |
| `invoice_link` | [InvoiceLink](#model-invoicelink) | ні |  |  |  |
| `is_paid` | [PaymentComplete](#model-paymentcomplete) | так |  |  |  |
| `payment_method` | [PaymentMethod](#model-paymentmethod) | ні |  |  |  |
| `payment_ref_id` | [PaymentId](#model-paymentid) | ні |  |  |  |

## SameDayData
<a id="model-samedaydata"></a>

Дополнительная информация для заявок В течение дня . Недоступно в России

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `delivery_interval` | object | так |  |  |  |

## SkipAct
<a id="model-skipact"></a>

Не показывать акт приема-передачи

- **Тип:** `boolean`

_Скалярний тип або enum без вкладених полів._

## SkipClientNotify
<a id="model-skipclientnotify"></a>

Не отправлять отправителю/получателю смс-уведомления, когда к нему направится курьер.

- **Тип:** `boolean`
- **Приклад:** `False`

_Скалярний тип або enum без вкладених полів._

## SkipDoorToDoor
<a id="model-skipdoortodoor"></a>

Отключить доставку до двери (выключить опцию "От двери до двери").

- **Тип:** `boolean`
- **Приклад:** `False`

_Скалярний тип або enum без вкладених полів._

## SkipEmergencyNotify
<a id="model-skipemergencynotify"></a>

Не отправлять уведомление запасному контактному лицу

- **Тип:** `boolean`
- **Приклад:** `False`

_Скалярний тип або enum без вкладених полів._

## SupplierInn
<a id="model-supplierinn"></a>

ИНН поставщика (10 или 12 цифр).

- **Тип:** `string`
- **Обмеження:** pattern: `^[A-Z0-9\\-]+$`
- **Приклад:** `3664069397`

_Скалярний тип або enum без вкладених полів._

## TaxiOffer
<a id="model-taxioffer"></a>

Предложение от Яндекс Доставки (актуально в течение некоторого времени).

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `offer_id` | [TaxiOfferId](#model-taxiofferid) | так |  |  |  |
| `price` | [Money](#model-money) | так |  |  |  |
| `price_with_vat` | [Money](#model-money) | ні |  |  |  |
| `valid_until` | string | ні | Время до которого действительно предложение на принятие заявки. Если значения нет, то ограничений по длительности предложения нет | format: `date-time`; nullable: yes | 2020-01-01T00:00:00.000Z |

## TaxiOfferId
<a id="model-taxiofferid"></a>

Идентификатор предложения

- **Тип:** `string`
- **Обмеження:** nullable: no
- **Приклад:** `28ae5f1d72364468be3f5e26cd6a66bf`

_Скалярний тип або enum без вкладених полів._

## V2ClaimInfo
<a id="model-v2claiminfo"></a>

Информация о заявке

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `callback_properties` | [CallbackProperties](#model-callbackproperties) | ні |  |  |  |
| `client_requirements` | [ClientRequirements](#model-clientrequirements) | ні |  |  |  |
| `comment` | string | ні | Общий комментарий к заказу |  | Ресторан |
| `corp_client_id` | [CorpClientId](#model-corpclientid) | ні |  |  |  |
| `created_ts` | string | так | Дата и время создания заявки | format: `date-time`; nullable: no | 2020-01-01T00:00:00.000Z |
| `current_point_id` | [ClaimPointId](#model-claimpointid) | ні |  |  |  |
| `due` | [Due](#model-due) | ні |  |  |  |
| `emergency_contact` | [ContactWithPhone](#model-contactwithphone) | ні |  |  |  |
| `error_messages` | array<[HumanErrorMessage](#model-humanerrormessage)> | ні | Список сообщений об ошибках |  |  |
| `eta` | [Eta](#model-eta) | ні |  |  |  |
| `id` | [ClaimId](#model-claimid) | так |  |  |  |
| `items` | array<[V2CargoItem](#model-v2cargoitem)> | так | Параметры товаров | minItems: `1` |  |
| `last_status_change_ts` | string | ні | Дата-время последнего изменения статуса | format: `date-time` | 2020-01-01T00:00:00.000Z |
| `matched_cars` | array<[MatchedCar](#model-matchedcar)> | ні | Информация о подобранном тарифе |  |  |
| `optional_return` | [OptionalReturn](#model-optionalreturn) | ні |  |  |  |
| `performer_cancel_reasons` | array<string> | ні | Причины, по которым курьер отменил доставку заказа |  |  |
| `performer_info` | [PerformerInfo](#model-performerinfo) | ні |  |  |  |
| `pricing` | [ClaimPricing](#model-claimpricing) | ні |  |  |  |
| `revision` | integer | так | Ревизия (int64). ревизия заявки соответствующая порядку сохраненных правок.
Меняется при редактировании | nullable: no |  |
| `route_id` | string | ні | Идентификатор машрута, в рамках которого доставляется заказ Если несколько заказов доставляются одним курьером, они будут иметь одинаковый route_id (Актуально только для доставки "В течение дня") |  | example |
| `route_points` | [V2ResponseCargoRoutePoints](#model-v2responsecargoroutepoints) | так |  |  |  |
| `same_day_data` | [SameDayData](#model-samedaydata) | ні |  |  |  |
| `shipping_document` | string | ні | Сопроводительные документы |  | example |
| `skip_act` | [SkipAct](#model-skipact) | ні |  |  |  |
| `skip_client_notify` | [SkipClientNotify](#model-skipclientnotify) | ні |  |  |  |
| `skip_door_to_door` | [SkipDoorToDoor](#model-skipdoortodoor) | ні |  |  |  |
| `skip_emergency_notify` | [SkipEmergencyNotify](#model-skipemergencynotify) | ні |  |  |  |
| `status` | [ClaimStatus](#model-claimstatus) | так |  |  |  |
| `taxi_requirements` | object | ні |  |  |  |
| `updated_ts` | string | так | Дата и время последнего обновления заявки | format: `date-time`; nullable: no | 2020-01-01T00:00:00.000Z |
| `user_request_revision` | string | так | Текущая версия изменений в заявке, переданная пользователем | nullable: no | example |
| `version` | integer | так | Версия (int64) |  |  |
| `warnings` | array<[ClaimWarning](#model-claimwarning)> | ні | Предупреждения по ходу обработки заявки |  |  |

## V2CargoItem
<a id="model-v2cargoitem"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `age_restricted` | boolean | ні | Нужно ли проверить возраст клиента при выдаче товара | default: `False` | False |
| `cost_currency` | [Currency](#model-currency) | так |  |  |  |
| `cost_value` | string | так | Цена за единицу товара в валюте cost_currency. Для страхования стоимости передайте фактическую цену груза | pattern: `^[0-9]+(\.[0-9]{1,2})?$`; nullable: no | 2 |
| `dropoff_point` | integer | ні | Идентификатор точки (int64), куда нужно доставить товар. Отличается от идентификатора в заявке. ATTENTION - в оригинальной спеке это поле обязательное но это различие с оригинальным CargoItem - поэтому чтобы их смерджить оно будет тут поэтому предполагаем что поле обязательно |  |  |
| `droppof_point` | integer | ні | deprecated, use dropoff_point
ATTENTION в ориниганльной V2CargoItem нет этого поля.
но это различие с оригинальным CargoItem - поэтому чтобы их смерджить оно будет тут |  |  |
| `extra_id` | string | ні | Краткий уникальный идентификатор товара (номер заказа в рамках заявки, как правило идентичен external_order_id) |  | БП-208 |
| `fiscalization` | [ItemFiscalization](#model-itemfiscalization) | ні |  |  |  |
| `pickup_point` | integer | так | Идентификатор точки (int64), откуда нужно забрать товар. Отличается от идентификатора в заявке. | nullable: no |  |
| `quantity` | integer | так | Количество товара в единицах (int64) | minimum: `1`; nullable: no |  |
| `size` | [CargoItemSizes](#model-cargoitemsizes) | ні |  |  |  |
| `title` | string | так | Наименование единицы товара | nullable: no | Плюмбус |
| `weight` | number | ні | Вес единицы товара в кг. В поле следует передавать актуальные значения. |  |  |

## V2ResponseCargoPoint
<a id="model-v2responsecargopoint"></a>

Информация по точкам маршрута

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `address` | [CargoPointAddress](#model-cargopointaddress) | так |  |  |  |
| `contact` | [ContactOnPoint](#model-contactonpoint) | так |  |  |  |
| `expected_visit_interval` | [ExpectedVisitInterval](#model-expectedvisitinterval) | ні |  |  |  |
| `external_order_cost` | [ExternalOrderCost](#model-externalordercost) | ні |  |  |  |
| `external_order_id` | string | ні | Номер заказа из системы клиента. Передается для точки типа destination |  | 100 |
| `id` | integer | так | Целочисленный идентификатор точки (int64) | nullable: no |  |
| `leave_under_door` | boolean | ні | Оставить посылку у двери |  |  |
| `meet_outside` | boolean | ні | Курьера встретят на улице у подъезда |  |  |
| `no_door_call` | boolean | ні | Не звонить в дверь |  |  |
| `payment_on_delivery` | [ResponsePaymentOnDelivery](#model-responsepaymentondelivery) | ні |  |  |  |
| `pickup_code` | [PickupCode](#model-pickupcode) | ні |  |  |  |
| `return_comment` | string | ні | Комментарий к причинам возврата груза |  | example |
| `return_reasons` | array<string> | ні | Причины возврата груза |  |  |
| `skip_confirmation` | [CargoPointSkipConfirmation](#model-cargopointskipconfirmation) | ні |  |  |  |
| `type` | [PointType](#model-pointtype) | так |  |  |  |
| `visit_order` | integer | так | Порядок посещения точки (нумерация начинается с 1) (int64) | nullable: no |  |
| `visit_status` | [PointVisitStatus](#model-pointvisitstatus) | так |  |  |  |
| `visited_at` | [PointVisitTime](#model-pointvisittime) | так |  |  |  |

## V2ResponseCargoRoutePoints
<a id="model-v2responsecargoroutepoints"></a>

Информация по точкам маршрута

- **Тип:** `array`
- **Обмеження:** minItems: `2`

- **Елементи масиву:** [V2ResponseCargoPoint](#model-v2responsecargopoint)

## VatCodeStrApi
<a id="model-vatcodestrapi"></a>

Ставка НДС. Возможные значения: vat_none - без НДС; vat0 - нулевая ставка НДС (применяется в редких случаях); vat10 - ставка НДС 10%; vat20 - ставка НДС 20%.

- **Тип:** `string`
- **Приклад:** `vat_none`

_Скалярний тип або enum без вкладених полів._

## XInternalMoney
<a id="model-xinternalmoney"></a>

Цена Decimal(19, 4)

- **Тип:** `string`
- **Обмеження:** pattern: `^-?[0-9]{1,14}(\.[0-9]{0,4})?$`
- **Приклад:** `12.5`

_Скалярний тип або enum без вкладених полів._

## DefaultError
<a id="model-defaulterror"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `code` | string | так |  | enum: `unknown_error`; nullable: no |  |
| `message` | string | так |  | nullable: no | Internal Error |

## ClaimCallback
<a id="model-claimcallback"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `claim_id` | [ClaimId](#model-claimid) | так |  |  |  |
| `updated_ts` | string | так | Дата и время последнего обновления заявки | format: `date-time`; nullable: no | 2020-01-01T00:00:00.000Z |
| `status` | [ClaimStatus](#model-claimstatus) | так |  |  |  |
| `performer_info` | [PerformerInfo](#model-performerinfo) | ні |  |  |  |
| `route_points` | array<[ClaimCallbackPointInfo](#model-claimcallbackpointinfo)> | так |  |  |  |

## ClaimCallbackPointInfo
<a id="model-claimcallbackpointinfo"></a>

Информация о точке для передачи в коллбэке

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `id` | integer | так | Целочисленный идентификатор точки (int64) | nullable: no |  |
| `uuid` | string | ні | Строковый аналог идентификатора точки | nullable: no |  |
| `type` | [PointType](#model-pointtype) | так |  |  |  |
| `visit_status` | [PointVisitStatus](#model-pointvisitstatus) | так |  |  |  |
| `visited_at` | [PointVisitTime](#model-pointvisittime) | так |  |  |  |

## DiscoveredRegion
<a id="model-discoveredregion"></a>

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `name` | string | так | Наименование региона | nullable: no | Санкт-Петербург |
| `id` | integer | так | Идентификатор региона во внутренних сервисах | nullable: no | 1 |
| `country` | string | так | Государство региона | nullable: no | Россия |

## ClaimCancelInfo
<a id="model-claimcancelinfo"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `cancel_state` | [CancelInfoCancelState](#model-cancelinfocancelstate) | так |  |  |  |
| `currency` | string | ні | Валюта, в которой ведется расчет |  | RUB |
| `price` | [Money](#model-money) | ні |  |  |  |
| `price_with_vat` | [Money](#model-money) | ні |  |  |  |

## ClaimCancelInfoByOrder
<a id="model-claimcancelinfobyorder"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

_Скалярний тип або enum без вкладених полів._

## DisposalAvailabilityType
<a id="model-disposalavailabilitytype"></a>

Тип доступности утилизации при отмене заказа Any: можно указать любое значение утилизации при отмене заказа FixTrue: изменение утилизации при отмене не возможно, она необходима в этом заказе FixFalse: изменение утилизации не возможно, она не может быть добавлена в данном заказе

- **Тип:** `string`
- **Обмеження:** enum: `Any`, `FixTrue`, `FixFalse`; nullable: no

- **Можливі значення:** `Any`, `FixTrue`, `FixFalse`

_Скалярний тип або enum без вкладених полів._

## ClaimInfoByDraft
<a id="model-claiminfobydraft"></a>

Информация о заявке на базе драфта из CPC

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `error_messages` | array<[HumanErrorMessage](#model-humanerrormessage)> | ні | Список сообщений об ошибках |  |  |
| `eta` | [Eta](#model-eta) | ні |  |  |  |
| `pricing` | [ClaimPricing](#model-claimpricing) | ні |  |  |  |
| `warnings` | array<[ClaimWarning](#model-claimwarning)> | ні | Предупреждения по ходу обработки заявки |  |  |

## ClaimInfoByOrder
<a id="model-claiminfobyorder"></a>

- **Тип:** `object`

_Скалярний тип або enum без вкладених полів._

## CargoOrderInfoByEvent
<a id="model-cargoorderinfobyevent"></a>

Информация о карго-заказе на базе событий карго заказа

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `status` | [ClaimStatus](#model-claimstatus) | так |  |  |  |
| `sharing_link` | string | ні | Ссылка для отслеживания маршрута. Доступна только для точек с типом 'destination' |  | example |
| `idempotencyKey` | string | так | Уникальный ключ идемпотентности обработанного события | format: `uuid`; nullable: no |  |
| `dispatchedAt` | string | так | Время обработанного события | format: `date-time`; nullable: no |  |
| `performer_info` | [PerformerInfo](#model-performerinfo) | ні |  |  |  |
| `points` | [CargoOrderPointsInfo](#model-cargoorderpointsinfo) | ні |  |  |  |

## PerformerContact
<a id="model-performercontact"></a>

Контакт курьера(телефон) для связи в рамках заказа. может быть подменным или оригинальным номером

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `ext` | string | так | Добавочный номер | nullable: no | 115 |
| `phone` | string | так | Номер телефона | nullable: no | 79099999998 |
| `ttl_seconds` | integer | так | Время, в течение которого этот номер действителен (int64) | nullable: no |  |

## CargoOrderPointsInfo
<a id="model-cargoorderpointsinfo"></a>

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `from` | [CargoOrderPointInfo](#model-cargoorderpointinfo) | так |  |  |  |
| `to` | [CargoOrderPointInfo](#model-cargoorderpointinfo) | так |  |  |  |

## CargoOrderPointInfo
<a id="model-cargoorderpointinfo"></a>

Информация о точке из карго-заказа

- **Тип:** `object`
- **Обмеження:** nullable: no

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `expected_visit_interval` | [ExpectedVisitInterval](#model-expectedvisitinterval) | ні |  |  |  |
| `visit_status` | [PointVisitStatus](#model-pointvisitstatus) | ні |  |  |  |
| `visited_at` | [PointVisitTime](#model-pointvisittime) | ні |  |  |  |

## CreatedCargoOrderInfo
<a id="model-createdcargoorderinfo"></a>

Информация о созданном карго-заказе

- **Тип:** `object`

| Поле | Тип | Обов'язкове | Опис | Обмеження | Приклад |
|---|---|---|---|---|---|
| `displayID` | string | так | Отображаемый идентификатор заказа | nullable: no |  |
| `orderID` | string | так | Идентификатор нового заказа | format: `uuid`; nullable: no | E98FB765-9474-4049-88A6-2BBE11D339D8 |
