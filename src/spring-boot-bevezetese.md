# Spring Boot

Ezekben a projektekben a Spring Boot alapjait mutatom be gyakorlati példákon keresztül. A részletes magyarázatok és lépések a dokumentációkban találhatók, melyeket itt tekinthetsz meg:

[Legrészletesebb leírásom a SpringBoot alapjairól.](https://github.com/Nagraggini/springboot-fundamentals)

[Spring Boot jegyzetem.](https://github.com/Nagraggini/springboot-for-beginners)

[Legegyszerűbb Spring Boot weboldal készítése.](https://github.com/Nagraggini/springboot-render)

[Animal Shelter projekt dokumentáció.](https://github.com/Nagraggini/animal-shelter)

[Student Registry projekt dokumentáció.](https://github.com/Nagraggini/student-registry-app)

**Bonyolultabb projektjeim**

https://github.com/Nagraggini/first-spring-boot-food-delivery-app-with-crud

https://github.com/Nagraggini/userLoginAndRegistration

https://github.com/Nagraggini/budget-tracker

[Spring Boot Project Structure for Real-World Applications (Best Practices)](https://www.youtube.com/watch?v=-tjlDhjCrMo&list=PLe4o91HFEtAL0eV8S0iTdXwbFcjK1-8QA&index=3)

SpringBoot alapok:

1. Controller
2. Services
3. Repository
4. Entity

Egy igazi backned rendszerben, nem csak egy funkció van, hanem rengeteg. Pl.: users, orders, payment, subscription, admin stb.

A tutorial projekt bemutatja a funkciókat több csomagban szétszórva. Az üzleti appokban, nem controller, services, repository-k szerint vannak csoportosítva a csomagok, hanem funkciók szerint (order, product, subscription, user).

A user-en belül lehet API, vagy controller, application, domain, business logic.

Például:

![alt text](assets/SpringBoot/structure.png)

Így könnyebb megérteni és skálázni.

A programozásban a scale (skálázás / skálázhatóság) azt a képességet jelenti, hogy egy rendszer vagy szoftver a növekvő terheléshez (több felhasználó, adat vagy kérés) alkalmazkodni tud anélkül, hogy lelassulna vagy összeomlana

# Annotációk

- @Component (Ez az összes többi annotáció őse (általános sztereotípia). Azt jelzi a Springnek, hogy az adott osztályt Spring Bean-ként kell kezelnie (példányosítania és az ApplicationContext-ben tárolnia), így később bárhova beinjectálható (@Autowired). Nem csak rendelésekre vagy felhasználókra vonatkozik, hanem bármilyen általános segédosztályra, ami nem illik bele a másik három kategóriába.)
- @Service (Az osztályokt jelöljük meg vele, amik az üzleti logikát tartalmazzák.)
- @Repository (Azok az osztályok, amik interaktálnak az adatbázissal.)
- @Controller [Összeköti a HTTP végpontokat (URL-eket) a háttérben futó Java metódusokkal, és eldönti, melyik weboldal (pl. Thymeleaf sablon) jelenjen meg a felhasználónak.]
