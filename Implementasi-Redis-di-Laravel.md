sebelum menggunakan redis di laravel, perlu dilakukan setup atau install module di laravel, masuk ke folder project, kemudian ketikkan

```
composer require predis/predis
```
perintah diatas adalah untuk menginstall module predis, module predis ini akan digunakan untuk koneksi dari laravel ke server redis

**Setup file config/database.php**
ubah phpredis
```
'client' => env('REDIS_CLIENT', 'phpredis'),
```
menjadi predis
```
'client' => env('REDIS_CLIENT', 'predis'),
```
