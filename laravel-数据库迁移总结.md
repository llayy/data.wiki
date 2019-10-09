1.新建表的迁移  
a.php artisan make:migration create_samples_table --create=samples  
b.完成up方法和down方法。up方法和down方法中的操作相反。  
c.php artisan migrate  
2.添加字段  
（1）本地开发阶段  
a.直接在对应的迁移文件中添加字段  
b.php artisan migrate:refresh --seed（相当于php artisan migrate:reset + php artisan migrate）  
（2）线上  
a.php artisan make:migration add_url_field_to_samples_table --table=samples  
b.完成up和down。  
c.php artisan migrate  
参考文档：https://blog.sbot.io/articles/12/Laravel-数据库迁移（Database-Migrations）操作实例  
3.安全删除migration文件  
（1）尚未运行php artisan migrate  
a.删除migrations目录下错误的migrations文件。  
b.重置composer文件加载项: composer dump-autoload  
c.然后就可以重新创建新的migrations文件了  
（2）已经运行php artisan migrate  
a.migrate:rollback  
b.如果a失败，  
·删除migrations目录下错误的migrations文件  
·重置composer文件加载项: composer dump-autoload  
·删除数据库里的表，重新生成migrations文件进行操作  
参考文档：https://blog.csdn.net/chajinglong/article/details/71192066  
