Pruebas realizadas:

@Test
    public void test1(){
        assertEquals("Comp", principal.analizar("alan, miam, martinez, 21, masculino, true"));
    }
    @Test
    public void test2(){
        assertEquals("Lugar", principal.analizar("campeche, 66° 45' 4\"E, 66° 34' 7\"O, false"));
    }
    @Test
    public void test3(){
        assertEquals("Liguilla_mx", principal.analizar("Puebla, 12, 345, false"));
    }
    @Test
    public void test4(){
        assertEquals("Liguilla_mx", principal.analizar("Tlaxcala, 123, 76767, true"));
    }

![Pruebas](https://www.deviantart.com/mimiplusone/art/Pruebas2-897837117)
[Pruebas](https://www.deviantart.com/mimiplusone/art/Pruebas2-897837117)