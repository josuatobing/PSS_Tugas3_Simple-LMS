# Simple LMS - Django ORM & Database Design

## Cara Menjalankan Project

1. Masuk ke folder project
cd tugas3-simple-lms

2. Jalankan Docker
docker-compose up -d --build

3. Jalankan migrasi database
docker-compose exec web python manage.py migrate

4. Buat superuser
docker-compose exec web python manage.py createsuperuser

5. Jalankan server
http://localhost:8000

6. Akses admin
http://localhost:8000/admin


## Data Models

- User (role: admin, instructor, student)
- Category (self-referencing)
- Course
- Lesson (ordering)
- Enrollment (unique constraint)
- Progress (tracking lesson completion)

## Query Optimization

### Tanpa Optimasi (N+1 Problem)

Query akan dipanggil berulang untuk setiap relasi.
Screenshot:
![N+1 Problem](screenshots/demo-n+1-problem.png)


### Perbandingan Query

Tanpa optimasi → jumlah query lebih banyak (N+1 problem)  
Dengan optimasi (`select_related`) → query lebih sedikit dan efisien  

Kesimpulan:
- Tanpa optimasi → boros query
- Dengan optimasi → performa lebih baik

## Django Admin

### Halaman Admin
![Admin](screenshots/halaman-admin.png)

### Category
![Category](screenshots/admin-category.png)

### Category (Fixtures)
![Category Fixtures](screenshots/admin-category-fixtures.png)

### Course
![Course](screenshots/admin-course.png)

### User Role
![User Role](screenshots/admin-user-role.png)

## Course List
![Course List](screenshots/course-list.png)

## Fixtures / Initial Data

### Add Fixtures
![Add Fixtures](screenshots/add-fixtures.png)

## Docker Containers
![Docker](screenshots/docker-compose_ps.png)

## Lesson Inline (Admin)
![Lesson Inline](screenshots/lesson-inline.png)