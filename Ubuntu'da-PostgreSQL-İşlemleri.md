### PostgreSQL kullanıcısı oluşturma
`sudo -u postgres createuser kullaniciadi`

### PostgreSQL veritabanı oluşturma
`sudo -u postgres createdb veritabaniadi`

### psql client programı çalıştırma
`sudo -u postgres psql`

### Kullanıcının şifresi ayarlama (psql programında iken)
`alter user "kullaniciadi" with encrypted password 'parola';`

### Kullanıcıya yetki tanımlama (psql programında iken)
`alter user "kullaniciadi" with superuser createdb createrole;`

### PostreSQL'i uzaktan erişime açma
/etc/postgresql/x/main/postgresql.conf dosyasındaki `listen_addresses='localhost'` satırı `listen_addresses='*'` olarak değiştilmeli

/etc/postgresql/x/main/pg_hba.conf dosyasına aşağıdaki satır eklenmeli
`host all all all md5`