To interact with the native image types on the various platforms that the *Shim.Drawing* assembly (and in the extension *Portable AForge* and *Portable Accord*) supports, the `System.Drawing.Bitmap` and `System.Drawing.Color` types provide explicit cast operators.

Here is a summary of the available cast operators on the supported platforms.

### .NET Framework

    using System.Windows.Media.Imaging;
    using System.Drawing;

    public static explicit operator BitmapSource(Bitmap);
    public static explicit operator Bitmap(BitmapSource);

    public static explicit operator System.Windows.Media.Color(Color);
    public static explicit operator Color(System.Windows.Media.Color);

### Windows 8.1 and Windows Phone 8.1

    using Windows.UI.Xaml.Media;
    using Windows.UI.Xaml.Media.Imaging;
    using System.Drawing;

    public static explicit operator ImageSource(Bitmap);
    public static explicit operator Bitmap(WriteableBitmap);

    public static explicit operator Windows.UI.Color(Color);
    public static explicit operator Color(Windows.UI.Color);

### Xamarin Android

    using System.Drawing;

    public static explicit operator Android.Graphics.Bitmap(Bitmap);
    public static explicit operator Bitmap(Android.Graphics.Bitmap);

Cast operators for `System.Drawing.Color` not available, since `System.Drawing.Color` struct is available as a first-class citizen in *Xamarin Android*.

### Xamarin iOS Unified API

    using CoreGraphics;
    using System.Drawing;

    public static explicit operator CGImage(Bitmap);
    public static explicit operator Bitmap(CGImage);

    public static explicit operator CGColor(Color);
    public static explicit operator Color(CGColor);

### Xamarin iOS Classic API

    using MonoTouch.CoreGraphics;
    using System.Drawing;

    public static explicit operator CGImage(Bitmap);
    public static explicit operator Bitmap(CGImage);

    public static explicit operator CGColor(Color);
    public static explicit operator Color(CGColor);