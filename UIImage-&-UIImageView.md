# UIImage & UIImageView

## UIImage
UIImage是UIKit中用于表示图片的类型，它可以将各种格式的图片（png、jpeg、jpg等）读进内存。UIImage有些常用的方法，比如：
1. UIImageWithNamed
2. UIImageWithData
等。

## UIImageView
UIImageView是用于展示图片的UIView类型，它可以接受一个UIImage，将图片展示出来。UIImageView中比较重要的一个功能就是对于不同尺寸的图片，可以提供特定的展示方式。
通过属性`contentMode`，可以设置UIImageView中图片的填充方式。设置UIImageView中的image属性，可以设置UIImageView的图片内容。