{
  "input": {
    "sdk": "Java",
    "testId": "txPrimary",
    "env": "CERT",
    "apiKey": "REDACTED_API_KEY",
    "apiSecret": "REDACTED_API_SECRET",
    "payload": {
      "requestType": "PaymentCardSaleTransaction",
      "transactionAmount": {
        "total": "12.04",
        "currency": "USD"
      },
      "paymentMethod": {
        "paymentCard": {
          "number": "5424180279791732",
          "securityCode": "977",
          "expiryDate": {
            "month": "12",
            "year": "24"
          }
        }
      }
    }
  },
  "results": {
    "Java": {
      "error": "malformed json response",
      "raw": "Error: Command failed: bindings/java/binding.sh  'eyJzZGsiOiJKYXZhIiwidGVzdElkIjoidHhQcmltYXJ5IiwiZW52IjoiQ0VSVCIsImFwaUtleSI6IjFQWkdpcE1lN1BnUUFJQ3k4NXF4aGNuY09FemxIelNZIiwiYXBpU2VjcmV0IjoiOUowb2FYQUFLTzJMQ3dGMiIsInBheWxvYWQiOnsicmVxdWVzdFR5cGUiOiJQYXltZW50Q2FyZFNhbGVUcmFuc2FjdGlvbiIsInRyYW5zYWN0aW9uQW1vdW50Ijp7InRvdGFsIjoiMTIuMDQiLCJjdXJyZW5jeSI6IlVTRCJ9LCJwYXltZW50TWV0aG9kIjp7InBheW1lbnRDYXJkIjp7Im51bWJlciI6IjU0MjQxODAyNzk3OTE3MzIiLCJzZWN1cml0eUNvZGUiOiI5NzciLCJleHBpcnlEYXRlIjp7Im1vbnRoIjoiMTIiLCJ5ZWFyIjoiMjQifX19fX0='\nException in thread \"main\" java.lang.NoClassDefFoundError: io/gsonfire/TypeSelector\n\tat binding$JsonUtils.<clinit>(binding.java:24)\n\tat binding$Tester.<init>(binding.java:90)\n\tat binding.main(binding.java:893)\nCaused by: java.lang.ClassNotFoundException: io.gsonfire.TypeSelector\n\tat java.net.URLClassLoader$1.run(URLClassLoader.java:372)\n\tat java.net.URLClassLoader$1.run(URLClassLoader.java:361)\n\tat java.security.AccessController.doPrivileged(Native Method)\n\tat java.net.URLClassLoader.findClass(URLClassLoader.java:360)\n\tat java.lang.ClassLoader.loadClass(ClassLoader.java:424)\n\tat sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:308)\n\tat java.lang.ClassLoader.loadClass(ClassLoader.java:357)\n\t... 3 more\n"
    }
  }
}


dependencies {
    compile 'io.swagger:swagger-annotations:1.5.22'
    compile "com.google.code.findbugs:jsr305:3.0.2"
    compile 'com.squareup.okhttp3:okhttp:3.14.2'
    compile 'com.squareup.okhttp3:logging-interceptor:3.14.2'
    compile 'com.google.code.gson:gson:2.8.5'
    compile 'io.gsonfire:gson-fire:1.8.3'
    compile group: 'org.apache.commons', name: 'commons-lang3', version: '3.9'
    testCompile 'junit:junit:4.12'
    compileOnly 'org.projectlombok:lombok:1.18.8'
    annotationProcessor 'org.projectlombok:lombok:1.18.8'
    compile 'commons-codec:commons-codec:1.14'
}