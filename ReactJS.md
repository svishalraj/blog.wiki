**Table rendering issue**

I had an issue of rendering a table using the following snippet:

    public render() {
        return(
            <div className="row">
                <h2> Task List </h2>
                <table className="table">
                    <thead>
                      <tr>
                       <th> Id </th>
                       <th> Task Name </th>
                       <th> Start time </th>
                       <th> End time </th>
                      </tr>
                    </thead>
                    <tbody>
                    {
                        this.state.tasks.map((task: Task) => {
                            <TaskRow task={task}/>
                        })
                    }
                    </tbody>
                </table>
            </div>
        );
    }

