جزوه جامع مقدماتی Jetpack Compose و اجزای اصلی UI:

***

## Jetpack Compose و مقدمات

Jetpack Compose فریمورکی برای ساخت رابط کاربری در اندروید با زبان کاتلین است که به جای XML، UI با کد نوشته می‌شود. کامپوننت‌ها توابعی با annotation `@Composable` هستند.

***

## کامپوننت‌های پایه

### 1. Column  
چیدمان عمودی است که کودک‌ها را زیر هم نمایش می‌دهد.

```kotlin
Column(
    verticalArrangement = Arrangement.spacedBy(8.dp),  // فاصله بین آیتم‌ها
    horizontalAlignment = Alignment.CenterHorizontally, // تراز افقی وسط
    modifier = Modifier.fillMaxHeight().padding(16.dp)  // اندازه و فاصله‌ها
) {
    Text("متن اول")
    Text("متن دوم")
}
```

***

### 2. Row  
چیدمان افقی است که آیتم‌ها را کنار هم چیده می‌کند.

```kotlin
Row(
    horizontalArrangement = Arrangement.SpaceBetween,   // فاصله بین آیتم‌ها
    verticalAlignment = Alignment.CenterVertically,     // ترازبندی عمودی وسط
    modifier = Modifier.fillMaxWidth().padding(8.dp)
) {
    Text("چپ")
    Text("وسط")
    Text("راست")
}
```

***

### 3. Box  
کانتینری برای قرار دادن عناصر روی هم یا با موقعیت دقیق.

```kotlin
Box(
    modifier = Modifier.size(150.dp).background(Color.LightGray)
) {
    Text("متن روی باکس", modifier = Modifier.align(Alignment.TopStart))
    Icon(Icons.Default.Star, contentDescription = "Star", modifier = Modifier.align(Alignment.BottomEnd))
}
```

***

### 4. Icon  
نمایش آیکون‌های از پیش تعریف شده یا سفارشی.

```kotlin
Icon(
    imageVector = Icons.Default.Favorite,
    contentDescription = "Favorite",
    tint = Color.Red,
    modifier = Modifier.size(40.dp)
)
```

***

### 5. Text  
نمایش متن با تنظیمات دلخواه.

```kotlin
Text(
    text = "سلام Compose",
    color = Color.Blue,
    fontSize = 24.sp,
    fontWeight = FontWeight.Bold,
    modifier = Modifier.padding(16.dp)
)
```

***

## نحوه رنگ‌دهی

- برای رنگ متن: پارامتر `color` در Text یا Icon  
- برای رنگ پس‌زمینه: Modifier با `background(color)` روی کامپوننت یا Box استفاده می‌شود.

مثال:

```kotlin
Text(
    text = "متن رنگی",
    color = Color.Green
)

Box(
    modifier = Modifier.size(100.dp).background(Color.Yellow)
)
```

***

## تنظیم سایز و اندازه

- `Modifier.size(width.dp, height.dp)`: اندازه ثابت  
- `Modifier.width(width.dp)` یا `Modifier.height(height.dp)`: فقط عرض یا ارتفاع  
- `Modifier.fillMaxWidth()`: پر کردن کل عرض موجود  
- `Modifier.fillMaxHeight()`: پر کردن کل ارتفاع  
- `Modifier.padding(size.dp)`: فاصله داخلی  
- `Modifier.align(Alignment.Center)`: تراز درون Box یا Row/Column

مثال:

```kotlin
Icon(Icons.Default.Star, modifier = Modifier.size(50.dp))  // آیکون بزرگ

Text("متن بزرگ", fontSize = 30.sp)

Box(modifier = Modifier.size(200.dp).background(Color.LightGray))
```


تمرین‌ها همراه با کد پاسخ‌شان برای آموزش آسان و کامل Jetpack Compose:

***

### تمرین ۱: صفحه خوش‌آمدگویی ساده

یک صفحه با سه متن در ستون بسازید که هر کدام رنگ و اندازه متفاوت داشته باشد.

```kotlin
@Composable
fun WelcomeScreen() {
    Column(
        modifier = Modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(10.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Welcome", color = Color.Blue, fontSize = 30.sp)
        Text(text = "To Jetpack Compose", color = Color.Green, fontSize = 24.sp)
        Text(text = "Enjoy coding!", color = Color.Red, fontSize = 20.sp)
    }
}
```

***

### تمرین ۲: نوار ابزار افقی

یک ردیف بسازید که سه متن کنار هم داشته باشد با رنگ متفاوت برای مرکز.

```kotlin
@Composable
fun ToolbarRow() {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp),
        horizontalArrangement = Arrangement.SpaceEvenly,
        verticalAlignment = Alignment.CenterVertically
    ) {
        Text(text = "Home", fontSize = 18.sp)
        Text(text = "Search", fontSize = 18.sp, color = Color.Magenta)
        Text(text = "Profile", fontSize = 18.sp)
    }
}
```

***

### تمرین ۳: کارت محصول ساده

یک باکس با پس‌زمینه و متن و آیکون ستاره که آیکون در گوشه پایین سمت راست باشد.

```kotlin
@Composable
fun ProductCard() {
    Box(
        modifier = Modifier
            .size(width = 250.dp, height = 150.dp)
            .background(Color.LightGray)
            .padding(16.dp)
    ) {
        Text(
            text = "Favorite Product",
            fontSize = 24.sp,
            fontWeight = FontWeight.Bold,
            modifier = Modifier.align(Alignment.TopStart)
        )
        Icon(
            imageVector = Icons.Default.Star,
            contentDescription = "Star",
            tint = Color.Yellow,
            modifier = Modifier.size(40.dp).align(Alignment.BottomEnd)
        )
    }
}
```

***

### تمرین ۴: صفحه پروفایل

ستونی شامل نام بزرگ در بالا، و یک ردیف شامل دو بخش «Followers» و «Following» با آیکون و متن.

```kotlin
@Composable
fun ProfileScreen() {
    Column(
        modifier = Modifier.padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.spacedBy(20.dp)
    ) {
        Text(
            text = "John Doe",
            fontSize = 30.sp,
            fontWeight = FontWeight.Bold
        )
        Row(
            horizontalArrangement = Arrangement.spacedBy(40.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Row(verticalAlignment = Alignment.CenterVertically) {
                Icon(
                    imageVector = Icons.Default.People,
                    contentDescription = "Followers"
                )
                Spacer(modifier = Modifier.width(8.dp))
                Text(text = "Followers", fontSize = 18.sp)
            }
            Row(verticalAlignment = Alignment.CenterVertically) {
                Icon(
                    imageVector = Icons.Default.PersonAdd,
                    contentDescription = "Following"
                )
                Spacer(modifier = Modifier.width(8.dp))
                Text(text = "Following", fontSize = 18.sp)
            }
        }
    }
}
```

***

### تمرین ۵: صفحه تنظیمات

ستونی از گزینه‌های تنظیمات به صورت ردیف‌هایی با متن و فضای مناسب.

```kotlin
@Composable
fun SettingsScreen() {
    Column(
        modifier = Modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(text = "Notifications", fontSize = 18.sp)
            // جای کلید روشن/خاموش
        }
        Row(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween,
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(text = "Dark Mode", fontSize = 18.sp)
            // جای کلید روشن/خاموش
        }
    }
}
```

***
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/03ce4748-4722-4a91-8af0-13b68164293f" />

