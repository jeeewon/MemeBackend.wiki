

dependencies {
    compileOnly('org.projectlombok:lombok')
    annotationProcessor('org.projectlombok:lombok')
    compile('org.springframework.boot:spring-boot-starter-web')
    compile('org.springframework.boot:spring-boot-starter-data-jpa')
    compile('org.springframework.boot:spring-boot-starter-security')
    testCompile('org.springframework.boot:spring-boot-starter-test')
    testCompile("org.springframework.security:spring-security-test")
    compile('org.springframework.boot:spring-boot-starter-jdbc')
    implementation 'io.jsonwebtoken:jjwt:0.9.1'
    //mysql
    compile('org.springframework.boot:spring-boot-starter-data-jpa')
    runtimeOnly 'mysql:mysql-connector-java'
    //s3
    implementation 'org.springframework.cloud:spring-cloud-starter-aws:2.2.6.RELEASE'
    compile 'pl.allegro.tech.boot:handlebars-spring-boot-starter:0.3.2'
    annotationProcessor "org.springframework.boot:spring-boot-configuration-processor"
}