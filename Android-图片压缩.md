
#Android图片压缩
##1. 质量压缩
	/**
	 *  通过降低图片质量压缩图片
	 *  @param image  需要压缩的位图
	 *  @param maxSize 压缩后图片大小的最大值，单位为KB
	 *  @return  压缩后的图片位图对象
	 * /
    public Bitmap compressByQuality(Bitmap image, int maxSize) {
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
         int compressRatio = 100;
        image.compress(Bitmap.CompressFormat.JPEG, compressRatio, baos);

        while(baos.toByteArray().length/1024 > maxSize) {
            baos.reset();
            compressRatio -= 10; /* 每轮迭代的压缩比例加大10% */
            image.compress(Bitmap.CompressFormat.JPEG, options, baos);
        }
        ByteArrayInputStream bais = new ByteArrayInputStream(baos.toByteArray());
        Bitmap bitmap = BitmapFactory.decodeStream(bais, null, null);
        return bitmap;
    }

##2. 尺寸压缩	
    /**
    * 通过压缩图片的尺寸来压缩图片大小
    *  @param pathName 图片的完整路径
    *  @param targetWidth  缩放的目标宽度
    *  @param targetHeight 缩放的目标高度
    *  @return   缩放后的图片
    */
	public Bitmap compressBySize(String pathName, int targetWidth, int targetHeight) {
		BitmapFactory.Options options = new BitmapFactory.Options();
		
		/* 不解析图片，只获取图片头部信息 */
		options.inJustDecodeBounds = true;  
		Bitmap bitmap = BitmapFactory.decodeFile(pathName, options);

		/* 获取图片的宽度和高度*/
		int imageWidth = options.outWidth;
		int imageHeight = options.outHeight;
		
		/* 计算宽度和高度的压缩比例*/
		int widthRatio = (int) Math.ceil(imageWidth / (float) targetWidth);
		int heightRatio = (int) Math.ceil(imageHeight / (float) targetHeight);
		
		/* 将宽度和高度中的较大缩放比例设置为最终的缩放比例 */
		if(widthRatio > 1 || heightRatio > 1) {
			if(widthRatio > heightRatio) {
				options.inSampleSize = widthRatio;
			} else {
				options.inSampleSize = heightRatio;
			}
		}
		
		/* 加载图片内容 */
		options.inJustDecodeBounds = false;
		return BitmapFactory.decodeFile(pathName, options);
	}

-----
    /**
    * 通过压缩图片的尺寸来压缩图片大小
    *  @param bitmap 图片的位图对象
    *  @param targetWidth  缩放的目标宽度
    *  @param targetHeight 缩放的目标高度
    *  @return   缩放后的图片
    */
	public Bitmap compressBySize(Bitmap bitmap, int targetWidth, int targetHeight) {
		/* 将位图输出到流中*/
		ByteArrayOutputStream baos = new ByteArrayOutputStream();
		bitmap.compress(Bitmap.CompressFormat.JPEG, 100, baos);
		
		BitmapFactory.Options options = new BitmapFactory.Options();	
		/* 不解析图片，只获取图片头部信息 */
		options.inJustDecodeBounds = true;  
		bitmap = BitmapFactory.decodeByteArray(baos.toByteArray(), 0, baos.toByteArray().length,  options);

		/* 获取图片的宽度和高度*/
		int imageWidth = options.outWidth;
		int imageHeight = options.outHeight;
		
		/* 计算宽度和高度的压缩比例*/
		int widthRatio = (int) Math.ceil(imageWidth / (float) targetWidth);
		int heightRatio = (int) Math.ceil(imageHeight / (float) targetHeight);
		
		/* 将宽度和高度中的较大缩放比例设置为最终的缩放比例 */
		if(widthRatio > 1 || heightRatio > 1) {
			if(widthRatio > heightRatio) {
				options.inSampleSize = widthRatio;
			} else {
				options.inSampleSize = heightRatio;
			}
		}
		
		/* 加载图片内容 */
		options.inJustDecodeBounds = false;
		Bitmap compressedBitmap = BitmapFactory.decodeByteArray(baos.toByteArray(), 0, baos.toByteArray().length, options);
		
		/* 及时回收对象 */
		recycle(bitmap);
		return compressedBitmap;
	}

	protected void recycle(Bitmap bitmap) {
		if(bitmap != null && !bitmap.isRecycled()) {
			bitmap.recycle();
			System.gc();
			bitmap = null;
		}
	}
	
-----