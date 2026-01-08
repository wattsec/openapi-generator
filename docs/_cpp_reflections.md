
https://brevzin.github.io/c++/2025/06/26/json-reflection/

https://github.com/jake-stewart/cpp-json/blob/main/json.hpp

https://github.com/getml/reflect-cpp

https://rfl.getml.com/


./mvnw clean install -DskipTests

java -jar modules/openapi-generator-cli/target/openapi-generator-cli.jar generate -i https://raw.githubusercontent.com/openapitools/openapi-generator/master/modules/openapi-generator/src/test/resources/3_0/petstore.yaml -g cpp-boost-beast-client  -o ../cpp_api_client