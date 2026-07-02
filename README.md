public class LinearRegression {

    public static void main(String[] args) {

        // Sample dataset
        double[] x = {1, 2, 3, 4, 5};
        double[] y = {2, 4, 5, 4, 5};

        int n = x.length;

        double sumX = 0, sumY = 0, sumXY = 0, sumX2 = 0;

        // Calculate sums
        for (int i = 0; i < n; i++) {
            sumX += x[i];
            sumY += y[i];
            sumXY += x[i] * y[i];
            sumX2 += x[i] * x[i];
        }

        // Calculate slope (m) and intercept (b)
        double m = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX * sumX);
        double b = (sumY - m * sumX) / n;

        System.out.println("Slope (m): " + m);
        System.out.println("Intercept (b): " + b);

        // Predict value for x = 6
        double xPredict = 6;
        double yPredict = m * xPredict + b;

        System.out.println("Predicted value for x = " + xPredict + " is " + yPredict);
    }
}