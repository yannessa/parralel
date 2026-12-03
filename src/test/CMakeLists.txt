find_package(OpenMP REQUIRED)

# Последовательная программа
add_executable(minirt-test minirt_test.cpp)
target_link_libraries(minirt-test PUBLIC minirt OpenMP::OpenMP_CXX)

# Параллельная программа
add_executable(minirt-test-openmp minirt_test_openmp.cpp)
target_link_libraries(minirt-test-openmp PUBLIC minirt OpenMP::OpenMP_CXX)
