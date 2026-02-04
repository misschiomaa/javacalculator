# Java Calculator (cloud-ready sample)

Small Java 8 calculator packaged as a WAR and wired for a simple CI/CD pipeline plus Infra-as-Code examples that provision a Jenkins host. Use this as a compact reference for “senior cloud engineer” patterns on a tiny project.

## Project layout
```
├── pom.xml                       # Maven build (WAR)
├── Jenkinsfile                   # CI/CD: build, test, package, deploy to Tomcat
├── jenkinsMain_playbook.yml      # Ansible playbook to provision Jenkins + Maven
├── hosts.ini                     # Example inventory for Jenkins host
└── src
    ├── main/java/com/ravi/cal/RaviCalculator/Calculator.java
    └── test/java/com/ravi/cal/RaviCalculator/CalculatorTest.java
```

## Prerequisites
- Java 8+
- Maven 3.6+
- (Optional) Ansible 2.12+ if running the provisioning playbook

## Build and test
```bash
mvn clean compile
mvn test
mvn clean package   # produces target/javaCalculator.war
```

## Run locally (CLI)
```bash
mvn clean compile
java -cp target/classes com.ravi.cal.RaviCalculator.Calculator 2 3
```

## CI/CD (Jenkinsfile)
Stages:
1) **Checkout** main branch  
2) **Build** with `mvn clean compile`  
3) **Test** with `mvn test`  
4) **Package** WAR artifact  
5) **Deploy**: copy WAR to a remote Tomcat host (keys/hosts provided externally)

Adjust the Deploy stage hosts/keys to your environment before use.

## Infra-as-Code: Jenkins bootstrap
`jenkinsMain_playbook.yml` provisions a Jenkins server (CentOS/Amazon Linux), installs Java, Git, Maven, sets PATH, opens port 8080, and prints the initial admin password.

Run (example):
```bash
ansible-playbook -i hosts.ini jenkinsMain_playbook.yml
```

## Quality gates
- Unit tests: JUnit4 in `CalculatorTest`
- Maven Surefire executed in pipeline

## Contributing
Keep changes minimal and tested (`mvn test`). Update this README when workflows or deployment targets change.
