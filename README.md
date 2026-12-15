<div align="center">
  <h1>ReliaQuest Coding Challenge</h1>
  <p><strong>👥 Search employee records and calculate salary rankings with Spring Boot.</strong></p>
  <p>
    <a href="#run-locally">🚀 Run locally</a> ·
    <a href="#employee-endpoints">📖 Endpoints</a> ·
    <a href="#tests-and-formatting">🧪 Tests</a> ·
    <a href="https://github.com/Sunagatov/ReliaQuestChallenge/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="build.gradle"><img alt="Java 17" src="https://img.shields.io/badge/Java_17-B45309?style=flat-square"></a>
    <a href="build.gradle"><img alt="Gradle" src="https://img.shields.io/badge/Gradle-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

The API listens on port `8111` and queries a separate employee service for search and salary data.

## 🔎 Check the ranking endpoints

Use a test service with three fictional employees and distinct salaries of 40,000, 60,000 and 50,000. Under `/api/v1/employee`, the `/highestSalary` route should report **60,000**. Compare the names from `/topTenHighestEarningEmployeeNames` with the same fixture.

Follow [the upstream client](src/main/java/com/reliaquest/api/client/EmployeeApiClient.java) into [the ranking logic](src/main/java/com/reliaquest/api/service/EmployeeService.java). The [service tests](src/test/java/com/reliaquest/api/service/EmployeeServiceTest.java) cover this layer independently of the HTTP routes.

## Run locally

Use JDK 17 and the included Gradle wrapper. The application code and build
are in the repository root. The mock server referenced in the original
challenge is absent from this checkout.

1. Start a compatible test service at `http://localhost:8112/api/v1/employee`
   or supply the full collection URL with the Spring property `employee.api.base-url`.
2. Run `./gradlew bootRun` from the repository root. To use a different upstream, pass `--args="--employee.api.base-url=http://localhost:8113/api/v1/employee"`.
3. Request `http://localhost:8111/api/v1/employee` to check the application.

See [application settings](src/main/resources/application.yml) and the
[HTTP client](src/main/java/com/reliaquest/api/client/EmployeeApiClient.java) for the service boundary.

## Employee endpoints

All paths are relative to `/api/v1/employee`. The
[controller interface](src/main/java/com/reliaquest/api/controller/IEmployeeController.java) defines the routes.

| Method | Path | Result |
| --- | --- | --- |
| GET | Base path | List employees |
| GET | `/search/{searchString}` | Find employees by name |
| GET | `/{id}` | Return one employee |
| GET | `/highestSalary` | Return the highest salary |
| GET | `/topTenHighestEarningEmployeeNames` | List the top earners by name |
| POST | Base path | Create an employee |
| DELETE | `/{id}` | Delete the employee and return their name |

[EmployeeInput](src/main/java/com/reliaquest/api/model/EmployeeInput.java) requires a name, a positive
integer salary, an age from 16 through 75 and a title.

## Upstream service contract

The client expects a JSON [response envelope](src/main/java/com/reliaquest/api/model/ApiResponse.java)
containing `data` and `status`. Collection reads return a list. Reads by ID
and creation return a single [employee](src/main/java/com/reliaquest/api/model/Employee.java). For deletion
the client sends the employee name in the request body to the collection
URL and expects a boolean result.

## Tests and formatting

Run `./gradlew test` with the test service available for integration tests.
Use `./gradlew spotlessCheck` to check formatting and `./gradlew spotlessApply`
to apply the configured formatter. See the [test sources](src/test/java/com/reliaquest/api).
