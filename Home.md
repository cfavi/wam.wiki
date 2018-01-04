Welcome to the wam wiki!

From com.samsung.roomspeaker3-4.1.23.com\smali\com\sec\android\app\qwertyremocon\rccore\TvRemoconApi.smali

    .method private static getInitVector()Ljava/security/spec/AlgorithmParameterSpec;
        .locals 2

        .prologue
        .line 621
        const/16 v0, 0x10

        new-array v0, v0, [B

        fill-array-data v0, :array_0

        .line 624
        new-instance v1, Ljavax/crypto/spec/IvParameterSpec;

        invoke-direct {v1, v0}, Ljavax/crypto/spec/IvParameterSpec;-><init>([B)V

        return-object v1

        .line 621
        nop

        :array_0
        .array-data 1
                0x71t
            0x6bt
            0x72t
            0x67t
            0x6ft
            0x61t
            0x6ct
            0x73t
            0x74t
            0x68t
            0x73t
            0x77t
            0x6et
            0x67t
            0x75t
            0x64t
        .end array-data
    .end method