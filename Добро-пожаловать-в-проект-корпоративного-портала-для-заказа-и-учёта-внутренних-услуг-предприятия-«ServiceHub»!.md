**Назначение** - портал предназначен для автоматизации и упорядочивания процессов заказа внутренних услуг компании. Система позволяет сотрудникам легко запрашивать необходимые сервисы, а ответственным подразделениям — эффективно управлять заявками, вести учёт и анализировать нагрузку.

**4. Примерная модель данных**

**Пользователи и роли**  

Users (Пользователи)  
  user_id (PK) - идентификатор пользователя  
  first_name - имя  
  last_name - фамилия  
  email - электронная почта  
  password_hash - хэш пароля  
  role_id (FK -> Roles) - роль пользователя  
  department_id (FK -> Departments) - отдел  
  manager_id (FK -> Users) - руководитель (ссылка на самого себя)  
  created_at - дата создания  

Roles (Роли)  
  role_id (PK) - идентификатор роли  
  role_name - название роли (Сотрудник, Руководитель, Администратор)  

Departments (Отделы)  
  department_id (PK) - идентификатор отдела  
  department_name - название отдела  

**Модуль транспорта**  

TransportRequests (Заявки на транспорт)  
  request_id (PK) - идентификатор заявки  
  user_id (FK -> Users) - сотрудник (автор заявки)  
  trip_type - тип поездки (transfer/service)  
  departure_point - пункт отправления  
  destination_point - пункт назначения  
  passengers_count - количество пассажиров  
  purpose - цель поездки  
  desired_datetime - желаемые дата и время  
  vehicle_type - тип автомобиля (passenger/bus/cargo)  
  status - статус (created/pending_approval/approved/completed/rejected)  
  approved_by (FK -> Users) - кто утвердил (руководитель)  
  approved_at - дата утверждения  
  assigned_vehicle - назначенный автомобиль  
  assigned_driver - назначенный водитель  
  created_at - дата создания  

**Модуль службы поддержки**  

Tickets (Тикеты)  
  ticket_id (PK) - идентификатор тикета  
  user_id (FK -> Users) - автор тикета  
  category - категория (equipment/software/access)  
  title - заголовок  
  description - описание проблемы  
  status - статус (new/in_progress/resolved/closed)  
  assigned_to (FK -> Users) - назначен на (администратора)  
  created_at - дата создания  
  updated_at - дата обновления  

TicketComments (Комментарии к тикетам)  
  comment_id (PK) - идентификатор комментария  
  ticket_id (FK -> Tickets) - тикет  
  user_id (FK -> Users) - автор комментария  
  message - текст сообщения  
  created_at - дата создания  

**Модуль питания**  

Dishes (Блюда)  
  dish_id (PK) - идентификатор блюда  
  dish_name - название блюда  
  description - описание  
  price - цена  
  image_url - ссылка на изображение  
  is_available - доступно для заказа  

Menus (Меню)  
  menu_id (PK) - идентификатор меню  
  menu_date - дата действия меню  
  dish_id (FK -> Dishes) - блюдо  
  available_quantity - доступное количество  

FoodOrders (Заказы питания)  
  order_id (PK) - идентификатор заказа  
  user_id (FK -> Users) - сотрудник  
  order_date - дата на которую заказ  
  status - статус (ordered/ready/completed/cancelled)  
  created_at - дата создания  

OrderItems (Элементы заказа)  
  item_id (PK) - идентификатор элемента  
  order_id (FK -> FoodOrders) - заказ  
  dish_id (FK -> Dishes) - блюдо  

**Модуль бронирования помещений**  

Rooms (Помещения)  
  room_id (PK) - идентификатор помещения  
  room_name - название помещения  
  room_type - тип (meeting_room/conference_hall/coworking)  
  capacity - вместимость  
  equipment - оборудование  
  requires_approval - требует согласования (true/false)  
  is_active - активно  

Bookings (Бронирования)  
  booking_id (PK) - идентификатор брони  
  room_id (FK -> Rooms) - помещение  
  user_id (FK -> Users) - автор брони  
  purpose - цель бронирования  
  start_time - время начала  
  end_time - время окончания  
  participants_count - количество участников  
  status - статус (pending/approved/rejected/cancelled)  
  approved_by (FK -> Users) - кто утвердил  
  approved_at - дата утверждения  
  created_at - дата создания  