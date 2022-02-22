# แนวคิด
จาก User Story 1 User story อาจจะมีหลาย scenario เช่น `success case`, `failed case`

ก็จะนำ scenario ต่าง ๆ มาเขียนเป็น acceptance test ด้วย ที่**สามารถรันได้ (executable)** และ **domain expert สามารถอ่านได้รู้เรื่อง (เป็น domain-specific language)**

**แล้วจึงค่อยทำการเขียนโค้ด แต่ละส่วนเพื่อทำให้ acceptance test ผ่าน คือให้พฤติกรรมที่เราต้องการ "drive" โค้ดท่ี่เราจะเขียน (เขียน test ก่อน ค่อยเขียนโค้ด)**

โดยทั่วไปจะพบว่า framework ในลักษณะ GIVEN-WHEN-THEN ค่อนข้างได้รับความนิยมสูง ซึ่งก็เป็นเครื่องมือที่ดี แต่ในกรณีนี้ที่รายละเอียดไม่ได้ซับซ้อนมาก จึงคิดว่าสามารถใช้การ**ตั้งชื่อ Test Case ให้สื่อความหมาย** และออกแบบ**โค้ดให้สามารถอ่านได้ง่ายแทน**น่าจะเหมาะสมกว่า

**โดยโครงสร้าง Acceptance Test ที่ทำ จะแบ่งเป็น 3 layers ดังนี้**
* **Acceptance Test** เป็นส่วนที่เขียน **"อธิบาย"** รายละเอียดของ scenario นั้น ๆ ในรูปแบบภาษาที่ domain expert สามารถเข้าใจได้
* **Domain-Specific Language (DSL)** เป็นส่วนที่นิยามว่า **"ประโยค"** จาก layer `Acceptance Test` มีกลไกการทำงานอย่างไร
* **Driver** เป็นส่วนที่นิยาม interaction ระหว่าง test กับ กับระบบที่จะ test (System Under Test, SUT) โดยทั่วไปตรงนี้จะเป็น Web Driver สำหรับ interact กับ web browser แต่ในกรณีนี้จะใช้เป็น เป็น REST API Driver แทน

# ตัวอย่าง acceptance test ที่ใช้
เช่นจาก [card #7](https://github.com/SSripilaipong/assignment-java-boot-camp/issues/7) เป็น User Story ที่มีรายละเอียดดังนี้
```
User ต้องสามารถเรียกดู default address ที่ save ไว้ได้
เพื่อเลือกนำไปใช้ในการชำระเงินของตะกร้าสินค้า
```

จากรายละเอียดของ User Story ซึ่งใน demo นี้จะมีแค่ 1 scenario คือ `success case`

จะนำมาสร้างเป็น acceptance test ขึ้นมา ชื่อว่า `shouldBeAbleToLoadSavedDefaultAddress` โดยมีรายละเอียดดังนี้

```java
@Test
void shouldBeAbleToLoadSavedDefaultAddress() {
    dsl.userLogin(USERNAME, PASSWORD);
    AddressResponse address = dsl.loadDefaultAddress();
    dsl.confirmAddress(address, "Santhapon Sripilaipong", "Somewhere in Thailand", 
        "12345", "Somewhere", "Krung Thep Maha Nakhon (Bangkok)",
        "0999999999");
}
```

ความพยายามคือต้องการทำให้ทุกขั้นตอนอ่านเข้าใจง่าย และใช้ภาษาที่สื่อความหมายถึง scenario ที่ทำอย่างตรงไปตรงมา

**โดย `dsl` (Domain-Specific Language) เป็น Component ที่ช่วยซ่อนรายละเอียดการทำงานของ `ประโยค` ต่าง ๆ เอาไว้**

# ตัวอย่าง Dsl method

```java
public void userLogin(String username, String password) {
    driver.loginWithUsernameAndPassword(username, password);
}
```

```java
public void confirmAddress(AddressResponse address, String fullName, String addressText, String postCode,
                           String district, String province, String phone) {
    assertEquals(fullName, address.getFullName());
    assertEquals(addressText, address.getAddress());
    assertEquals(postCode, address.getPostCode());
    assertEquals(district, address.getDistrict());
    assertEquals(province, address.getProvince());
    assertEquals(phone, address.getPhone());
}
```

โดย `driver` เป็น Component ที่ทำการ interact กับระบบโดยตรง โค้ดภายใน driver จะขึ้นอยู่กับระบบที่เราจะทำการ test ว่าเราจะ test ด้วย Rest Api, Web Browser, หรือ protocol อื่น ๆ ในกรณีนี้เป็น Rest Api

**ทำให้เราสามารถ implement หรือแก้ไข driver ได้ โดยไม่กระทบกับตัว `acceptance test` และ `dsl`**

# ตัวอย่าง Driver method

```java
public void loginWithUsernameAndPassword(String username, String password) {
    ResponseEntity<LoginSuccessResponse> response =
            requester.post("/login", new LoginRequest(username, password), LoginSuccessResponse.class);
    assert response.getStatusCode() == HttpStatus.OK && response.getBody() != null;
    userToken = response.getBody().getToken();
}
```

โดย `requester` เป็นตัวช่วยให้ทำการ request ไปที่ Rest Api ได้ง่ายขึ้น (เขียนทับ TestRestTemplate; อาจจะไม่จำเป็นก็ได้ 55)