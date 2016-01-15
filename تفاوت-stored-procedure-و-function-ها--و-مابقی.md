![DataType](http://i.stack.imgur.com/HGYoK.png)stored procedure ها یک بار فقط کامپایل می شود ولی در توابع در هر بار استفاده کامپایل می شود!
توابع لاگ ها رو ثبت نمی کنند ولی stored procedure لاگ ذخیره می کنه!
try , catch در توابع وجود نداره ولی در stored procedure موجوده!
/**********************************************/
مراحل اجرای یک query
query Parsing
query Optimizer
1. index1
2. cach
query execution
1. Execution Plan کاربرد آن برای کاهش هزینه ها می باشد!ودر stored procedure کاربرد دارد!
کلید های اصلی از نوع cluster می باشند!

تابع قابل استفاده دردستورات dml می باشد.
در where , having نمی توان SP زد!
توابع در  join  ها میتوانند استفاده شوند!
در قسمت programmability , type  میتوان نوع های جدیدی که داخل خود دارد!
تفاوت varchar , nvarchar در varchar پردازش بیشتری برای تبدیل به Nvarchar وجود داره ولی nvarchar فضای بیشتری نیاز داره!
بهترین بازدهی sqlserver با رم 4 گیگ هست!
در Select های تو در تو به ازای هر رکورد N رکورد پیمایش میشود و به جای آن از Outer Apply استفاده می کنیم!
OuterApply زمانی استفاده میشود که هیچ کلید ارتباطی نداریم و میخواهیم فقط جدول هایی را به هم بچسبانیم!
http://stackoverflow.com/questions/9275132/real-life-example-when-to-use-outer-cross-apply-in-sql
cast , convert که convert builtin می باشد که دارای سرعت بهتری است!
برای ایندکس گذاری میتوان حداکثر 999 تا بر روی هر فیلد ایجاد کرد و بر روی جداول و ویو ها وبر روی nvarchar max و image و تکست نمیتوان ایندکس گذاری کرد!
دونوع ایندکس گذاری Cluster index و None Cluster !
none cluster میتواند مقادیر تکراری بگیره!
cluster نمیتواند مقادیر تکراری بگیرد و کلید اصلی از این نوع می باشد!
روی یک جدول حداکثر یک cluster میتوان تعریف کرد و 999 تا none cluster!
composit index کلید های ترکیبی
ترتیت کالم ها در ترکیبی مهم است !
unique index:
1- primery cluster
2- unique none cluster
cover index ترکیب چن تا ستون.
قوانین: 
1-جداولی که آپدیت زیادی دارند ایندکس کم گذاشته شوند!
2-جداولی که تغیر زیادی ندارند ایندکس گذاری زیاد شوند!
3-جداولی که داده زیادی ندارند ایندکس گذاری نشوند!

بللللللللللللله

Pivot & Unpivot