# hww20
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Web Page Task</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }

        /* Table Styling */
        table {
            border-collapse: collapse;
            width: 300px;
            text-align: left;
        }

        th, td {
            border: 2px solid black;
            padding: 10px;
        }

        /* Header row background */
        th {
            background-color: #808080;
            color: white;
        }

        /* Alternating row colors as per the image */
        .yellow-row {
            background-color: yellow;
        }

        .white-row {
            background-color: white;
        }

        /* Fixed Div Styling */
        .fixed-box {
            position: fixed;
            top: 30px;
            right: 30px;
            width: 150px;
            height: 150px;
            border: 3px solid #6B8E23; /* Olive green border */
            padding: 10px;
            background-color: white;
            font-size: 18px;
        }
    </style>
</head>
<body>

    <table>
        <thead>
            <tr>
                <th>Firstname</th>
                <th>Lastname</th>
            </tr>
        </thead>
        <tbody>
            <tr class="yellow-row">
                <td>1</td>
                <td>1</td>
            </tr>
            <tr class="white-row">
                <td>2</td>
                <td>2</td>
            </tr>
            <tr class="yellow-row">
                <td>3</td>
                <td>3</td>
            </tr>
        </tbody>
    </table>

    <div class="fixed-box">
        This div element has position: fixed;
    </div>

</body>
</html>
